# Hiddify Manager (Docker)

Ansible-роль ставит [Hiddify Manager](https://hiddify.com/) на Ubuntu через официальный Docker-стек: panel + MariaDB + Redis.

Машина должна быть **целиком под Hiddify**: контейнер работает в host-сети с privileged и занимает 80/443 и порты прокси. Рядом другой веб-сервер или панель обычно не уживутся.

## Установка роли

```bash
ansible-galaxy install -p roles git+https://github.com/Xolog/ansible_hiddify_manager.git,master,xolog.hiddify_manager
```

Или через requirements:

```yaml
- src: https://github.com/Xolog/ansible_hiddify_manager.git
  version: master
  name: xolog.hiddify_manager
```

## Что нужно до запуска

1. Ubuntu 22.04 / 24.04 / 26.04.
2. Уже установленные Docker и Docker Compose plugin (роль их не ставит).
3. Два пароля в Ansible Vault:
   - `hiddify_manager_mysql_password`
   - `hiddify_manager_redis_password`

Без паролей роль упадёт на проверке.

## Пример playbook

```yaml
- name: Install Hiddify Manager
  hosts: hiddify_manager
  become: true
  roles:
    - xolog.hiddify_manager
```

Host vars (обычные):

```yaml
hiddify_manager_dir: /opt/hiddify-manager
hiddify_manager_image_tag: latest
hiddify_manager_pull: true
hiddify_manager_show_admin_link: true
```

Vault (`hiddify_manager_vault.yml`, зашифровать):

```yaml
hiddify_manager_mysql_password: "..."
hiddify_manager_redis_password: "..."
```

После старта роль попробует вывести admin link. Если контейнер ещё прогревается — ссылки может не быть; позже:

```bash
docker exec hiddifymanager hiddify admin
```

Дальше откройте ссылку в браузере и пройдите Quick Setup / домен по документации Hiddify.

## Где что лежит

| На хосте | Зачем |
|---|---|
| `/opt/hiddify-manager/docker-data/` | Данные панели, сертификаты, логи, бэкапы |
| `/opt/hiddify-manager/docker-data/mariadb_data/` | База |
| `/opt/hiddify-manager/docker-data/redis_data/` | Redis |

Файла `docker.env` на диске **нет**: пароли приходят из vault и передаются в контейнеры при деплое. Source of truth для секретов — vault. Имеет смысл бэкапить весь `docker-data/`.

## Полезные переменные

| Переменная | По умолчанию | Смысл |
|---|---|---|
| `hiddify_manager_dir` | `/opt/hiddify-manager` | Каталог с данными |
| `hiddify_manager_image_tag` | `latest` | Тег образа panel (`latest` / `beta` / `v…`) |
| `hiddify_manager_pull` | `true` | Тянуть образы при каждом прогоне |
| `hiddify_manager_show_admin_link` | `true` | Печатать admin link в конце play |

Полный список — в `defaults/main.yml`.

## Повседневные команды

На сервере:

```bash
docker ps
docker logs -f hiddifymanager
docker exec hiddifymanager hiddify
docker restart hiddifymanager
```

Обновление образа: поменяйте тег при необходимости и снова прогоните playbook (при `hiddify_manager_pull: true` подтянет свежий image).
