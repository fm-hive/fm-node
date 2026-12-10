# Установка и настройка

## Настройка

Для первичной установки нужно скопировать конфиг ноды из дефолтного.

`cp config.yaml.example config.yaml`

### Пример настройки с nginx

`cd /etc/nginx/sites-enabled && ln -s /opt/fm/etc/nginx/fm.conf`

### Установка не в корень

Допустим, установка в https://example.com/other_path/.
В конфиге `config.yaml` ноды:

```
node:
  base_url: "https://example.com/other_path"  # Public base URL for invites
  random_url_path: "other_path"               # префикс
```

nginx — `etc/nginx/fm.conf.prefixed`

```
cd /etc/nginx/sites-enabled && ln -s /opt/fm/etc/nginx/fm.conf.prefixed
```

Путь `/other_path/app/` должен быть прописан в `app/fm-config.js`.

```
window.__FM_CONFIG__ = { base: '/other_path/app/' }   # app/fm-config.js
```

При раздаче `app`/`docs` через nginx alias (а не через проксирование в ноду,
как в `fm.conf.prefixed`) fallback SPA обязан включать префикс:

```
location /other_path/app/ {
    alias /opt/fm/app/;
    try_files $uri $uri/ /other_path/app/index.html;
}
```

И проверьте, что в `http {}` есть `include mime.types;` (или свои `types`):
без таблицы типов nginx отдаёт js/css как `text/plain` (`default_type`), и
браузер блокирует модульные скрипты. При проксировании в ноду типы
проставляет сама нода.

### Прокси и VPN

Исходящие соединения ноды можно пустить через HTTP/SOCKS5-прокси или VPN.
Примеры и различия с reverse proxy: [service/proxy.md](service/proxy.md).
