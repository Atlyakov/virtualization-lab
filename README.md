# Лабораторная работа № 5. Виртуализация и контейнеризация (Notes Team)

Развертывание веб-приложения **Notes App** (Python, Flask, Waitress, SQLite) в Docker-контейнере внутри виртуального Linux-сервера с постоянным хранилищем, ограничениями ресурсов и автозапуском после перезагрузки ВМ.

## Состав команды и вклад участников

Группа ИТ-5, 2 курс:

- **Речкалова Полина** — *Сборка образа notes-app: v1 , создание именованного тома notes-data , запуск контейнера с лимитами ( - - cpus=0.5 ,
-memory=256m ), политикой restart=unless-stopped и непривилегированным пользователем ( uid=10001 ). Проверка веб-интерфейса, /health, логов, docker inspect, docker stats и сравнение ВМ с контейнером (unme -r , hostname , PID 1). Оформление итогового отчета: заполнение таблиц, сборка скриншотов и
ответы на контрольные вопросы. Подготовка README.md
- **Атляков Артем** — * Создание и настройка ВМ 1ab-server в VirtualBox, установка Ubuntu Server,
проверкаресурсов (1scpu, free -h, 1sblk, systemd-detect-virt). Настройка сети NAT с пробросом портов ( 2222 , 8080), настройка SSH-доступа
по ключу и установка Docker Engine ( hello-wor 1d , автозапуск службы). Обновление приложения до версии 2.0 , сборка notes-app: v2 , пересоздание
контейнера с проверкой сохранности тома notes-dota и тестирование автозапуска после sudo reboot . Публикация репозитория с тегами v1.0 и v2.0

## Структура репозитория

```text
virtualization-lab/
├── app/
│   ├── app.py
│   └── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Параметры виртуальной машины и сети

- **Гипервизор:** Oracle VirtualBox
- **Имя ВМ:** `lab-server`
- **Гостевая ОС:** Ubuntu Server 24.04.5 LTS (`x86_64`, ядро `6.8.0-163-generic`, без GUI)
- **Ресурсы ВМ:** 2 vCPU, 4 ГиБ RAM, диск 25 ГБ
- **Пользователь ВМ:** `server` (с правами `sudo`)
- **Сеть:** NAT (IP внутри ВМ: `10.0.2.15`) с пробросом портов на loopback-интерфейс физического хоста:

| Назначение | Протокол | Адрес хоста | Порт хоста | Порт ВМ |
| --- | --- | --- | ---: | ---: |
| SSH | TCP | `127.0.0.1` | 2222 | 22 |
| HTTP (Notes App) | TCP | `127.0.0.1` | 8080 | 8080 |

## Подключение по SSH

Подключение с основного компьютера по SSH-ключу (`ed25519`):

```bash
ssh -o PreferredAuthentications=publickey -p 2222 server@127.0.0.1
```

## Развертывание приложения (v1.0)

Все команды Docker выполняются внутри ВМ через SSH в корне репозитория (`~/virtualization-lab`).

1. Сборка образа `notes-app:v1`:

```bash
docker build -t notes-app:v1 .
```

2. Создание именованного тома для базы данных SQLite:

```bash
docker volume create notes-data
```

3. Запуск контейнера с ограничениями ресурсов (0.5 CPU, 256 MiB RAM) и политикой автоперезапуска:

```bash
docker run -d \
  --name notes-app \
  -p 8080:8000 \
  -v notes-data:/app/data \
  -e APP_NAME="Notes Team" \
  --cpus=0.5 \
  --memory=256m \
  --restart=unless-stopped \
  notes-app:v1
```

После запуска приложение доступно в браузере основной ОС по адресу: `http://127.0.0.1:8080`.

## Обновление приложения до v2.0

1. Изменить `APP_VERSION` в `app/app.py` с `"1.0"` на `"2.0"` и собрать новый образ (сохраняя `v1`):

```bash
docker build -t notes-app:v2 .
```

2. Остановить и удалить старый контейнер (том `notes-data` не удаляется):

```bash
docker stop notes-app
docker rm notes-app
```

3. Запустить новый контейнер с тем же томом и параметрами:

```bash
docker run -d \
  --name notes-app \
  -p 8080:8000 \
  -v notes-data:/app/data \
  -e APP_NAME="Notes Team" \
  --cpus=0.5 \
  --memory=256m \
  --restart=unless-stopped \
  notes-app:v2
```

## Проверка состояния сервиса

- Проверка доступности и чтения БД (из ВМ или основной ОС):

```bash
curl -i http://127.0.0.1:8080/health
```

- Статус контейнера, логи, непривилегированный пользователь (`uid=10001`), потребление и лимиты ресурсов:

```bash
docker ps
docker logs notes-app
docker exec notes-app id
docker stats --no-stream notes-app
docker inspect -f 'NanoCpus={{.HostConfig.NanoCpus}} | Memory={{.HostConfig.Memory}} | Restart={{.HostConfig.RestartPolicy.Name}} | Mounts={{.Mounts}}' notes-app
```

- Проверка автозапуска после перезагрузки ВМ:

```bash
uptime -s
sudo reboot
# После повторного входа по SSH:
uptime -s && docker ps && curl -i http://127.0.0.1:8080/health
```
