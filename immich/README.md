# Immich на strlts-server

Фото й відео, заміна Google Photos. Версія **v4.0.0**.

## Рішення

- Користувач один: власник.
- Доступ: домашня мережа, `http://192.168.0.222:2283`, з будь-якого пристрою. Через Tailscale
  теж відкривається (`http://100.84.72.107:2283`), бо це той самий порт. В інтернет не виходить:
  на роутері порт 2283 не прокинутий і **не має бути прокинутий**.
- Опубліковані Docker-порти обходять UFW, тому правило `ufw allow` для 2283 не потрібне і нічого б
  не обмежило.
- Фото поки лежать на NVMe у `~/services/immich/library` (до ~100 ГБ). Коли з'являться HDD, папка
  переїде туди (розділ «Переїзд на HDD»). База лишається на NVMe.
- Контейнери не бачать домашню мережу й tailnet: міст `immich-net` доданий у `docker-lan-egress`
  (server-shell). Інтернет у них є: при першому запуску ML-моделі качаються з Hugging Face.
- Перший етап — **тестовий запуск**: підняти, перевірити, зупинити до покупки дисків.
- Бекапу оригіналів поки немає: справжніх фото на сервері ще не буде. Перед тим як видаляти фото з
  iCloud/Google, бекап обов'язковий. Immich сам щодня о 02:00 робить дамп бази в
  `library/backups`, але фото в цей дамп не входять.

| Контейнер | Ліміт RAM | Що робить |
|---|---|---|
| `immich_server` | 3 ГБ | вебінтерфейс, API, мініатюри, відео |
| `immich_machine_learning` | 3 ГБ | обличчя, пошук за описом (CPU) |
| `immich_postgres` | 2 ГБ | база |
| `immich_redis` | 256 МБ | черги задач |

## Тестовий запуск (перший раз)

### 1. Правила LAN для контейнерів (потрібен sudo)

З ПК скопіювати оновлені файли `server-shell/scripts/phase1/files/docker-lan-egress` і
`docker-lan-egress.service` у `~/hardening/files/` на сервері, потім на сервері:

```sh
sudo bash ~/hardening/05-docker-lan-egress.sh --check   # показує, що зміниться
sudo bash ~/hardening/05-docker-lan-egress.sh
sudo iptables -S DOCKER-USER | grep -c immich-net        # 7
```

Сім правил для `immich-net` можна додати ще до появи моста: вони спрацюють, щойно Immich
створить мережу. Там же мають бути правила для `pd-edge`, `pd-egress` і `mc-net`.

### 2. Встановлення (без sudo)

```sh
git clone <repo> ~/services          # або скопіювати папку server-services
cd ~/services/immich
cp .env.example .env && chmod 600 .env
sed -i "s/^DB_PASSWORD=$/DB_PASSWORD=$(openssl rand -hex 24)/" .env
grep -c '^DB_PASSWORD=.\{48\}$' .env  # 1
docker compose config --quiet && echo ok
docker compose up -d
```

Перший запуск качає образи (~2–3 ГБ) і створює `library/`, `postgres/`, `cache/`.

```sh
docker compose ps    # усі 4: running, server/ml/postgres — healthy (до 1–2 хв)
```

### 3. Перевірки

```sh
# Веб відповідає
curl -s http://127.0.0.1:2283/api/server/ping                    # {"res":"pong"}
# Контейнери не бачать LAN і tailnet: усі рядки «blocked», жодного «REACHABLE»
for ip in 192.168.0.1 192.168.0.222 100.84.72.107; do
  docker exec immich_server node -e "fetch('http://$ip',{signal:AbortSignal.timeout(4000)}).then(()=>console.log('$ip REACHABLE')).catch(()=>console.log('$ip blocked'))"
done
# Інтернет є (потрібен для ML-моделей)
docker exec immich_server node -e "fetch('https://huggingface.co',{signal:AbortSignal.timeout(8000)}).then(r=>console.log('internet',r.status)).catch(e=>console.log('NO internet',e.message))"
# Пам'ять у межах лімітів
docker stats --no-stream $(docker compose ps -q)
```

З ПК:

1. Відкрити `http://192.168.0.222:2283` → створити акаунт адміна (довгий пароль, з менеджера паролів).
2. **Administration → Settings → Storage Template** → увімкнути (шаблон на кшталт
   `{{y}}/{{y}}-{{MM}}-{{dd}}/{{filename}}`). Робиться до першого справжнього завантаження, щоб фото
   лягали в папки за датою.
3. Завантажити 3–5 тестових фото (бажано з обличчями) і одне коротке відео.
4. Через 1–2 хвилини: мініатюри є, відео грає, в **Explore** з'явились обличчя, пошук «собака»
   чи «море» щось знаходить. Перший раз ML качає моделі, це видно в
   `docker compose logs -f immich-machine-learning`.
5. З телефона в домашньому Wi-Fi теж відкривається `http://192.168.0.222:2283`.

### 4. Прибрати тест і зупинити

1. Видалити тестові фото й відео, потім очистити кошик (Trash → Empty).
2. На сервері:

```sh
cd ~/services/immich
docker compose stop
docker compose ps -a   # усі 4: exited
```

Після ребуту сервера контейнери **не** піднімуться самі (`restart: unless-stopped`). У панелі вони
видні у вкладці контейнерів як зупинені. Акаунт, налаштування й завантажені ML-моделі лишаються.

## Повторний запуск

```sh
cd ~/services/immich && docker compose start
```

Запускати через compose, а не по одному з панелі: сервер стартує лише після бази й redis.
Зупиняти через `docker compose stop`, не `down`.

## Переїзд на HDD (пізніше)

1. `docker compose stop`.
2. Змонтувати диск (напр. `/mnt/photos`, ext4) і перенести фото:
   `sudo rsync -aHAX ~/services/immich/library/ /mnt/photos/immich/`.
3. У `.env`: `UPLOAD_LOCATION=/mnt/photos/immich`. `DB_DATA_LOCATION` не чіпати: база лишається на NVMe.
4. `docker compose up -d`, перевірити, що старі фото відкриваються, і лише тоді видалити
   `~/services/immich/library`.

## Оновлення

Dependabot раз на тиждень відкриває PR з новою версією. Перед злиттям читати release notes:
у мажорних версіях бувають breaking changes. На сервері:

```sh
cd ~/services && git pull && cd immich && docker compose pull && docker compose up -d
```

## Відкат / видалення

```sh
cd ~/services/immich
docker compose down                 # контейнери й мережа, дані лишаються
docker volume rm immich_model-cache # ML-моделі (скачаються знову)
sudo rm -rf library postgres cache  # УСІ фото й база, незворотно
```

Правила `immich-net` у `docker-lan-egress` можна лишити: без моста вони нічого не роблять.
