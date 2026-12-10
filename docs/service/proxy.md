# Прокси и VPN

Узел и `fmclient` могут работать через **forward proxy** (исходящие
соединения к другим узлам). Это не то же самое, что reverse proxy перед API:
reverse proxy принимает входящие запросы клиентов, а forward proxy
используется самой нодой/клиентом для доступа наружу.

Поддерживаются:

- HTTP-прокси (`http://`);
- HTTP-прокси с TLS до самого прокси (`https://`);
- SOCKS5 (`socks5://`, `socks5h://`);
- стандартные переменные окружения `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`
  (`proxy: env`);
- VPN в TUN-режиме — без настройки прокси, маршрутизацией занимается ОС.

## fmnode

### HTTP-прокси

```yaml
outbound:
  http:
    proxy: "http://127.0.0.1:3128"
```

Если прокси требует авторизации, используйте отдельные поля:

```yaml
outbound:
  http:
    proxy: "http://127.0.0.1:3128"
    proxy_username: "fmuser"
    proxy_password: "secret"
```

`proxy_username` / `proxy_password` имеют приоритет над `user:pass@` в URL.
Пароль в URL должен быть URL-encoded (`@` → `%40`, `:` → `%3A` и т.п.).

### SOCKS5

```yaml
outbound:
  http:
    proxy: "socks5://127.0.0.1:1080"
    proxy_username: "fmuser"   # необязательно
    proxy_password: "secret"   # необязательно
```

`socks5h://` означает удалённое разрешение имён (DNS через прокси). В
текущей версии Go `socks5` и `socks5h` обрабатываются одинаково — имя peer'а
передаётся прокси.

### Переменные окружения

```yaml
outbound:
  http:
    proxy: "env"
```

Нода будет использовать стандартные:

```bash
export HTTPS_PROXY=http://127.0.0.1:3128
export HTTP_PROXY=http://127.0.0.1:3128
export NO_PROXY=localhost,127.0.0.1,.lan
```

Для `proxy: env` нельзя одновременно задавать `proxy_username` /
`proxy_password`: положите учётные данные в `HTTPS_PROXY`/`HTTP_PROXY`
(`http://user:pass@host:port`).

### Прямое соединение

```yaml
outbound:
  http:
    proxy: ""
```

То же самое: `proxy: direct` или `proxy: none`.

### Переменные окружения конфигурации

Помимо YAML, параметры можно задать через:

```bash
FM_OUTBOUND_HTTP_PROXY=http://127.0.0.1:3128
FM_OUTBOUND_HTTP_PROXY_USERNAME=fmuser
FM_OUTBOUND_HTTP_PROXY_PASSWORD=secret
```

### Что покрывается

Прокси применяется ко всем исходящим HTTP-запросам ноды:

- доставка пакетов и `send_receive` между узлами;
- HELLO, NEW_ECHO и другие broadcast-запросы;
- merge и периодический poll;
- fallback HTTP в протокольном процессоре;
- probe страницы camouflage.

Files transport прокси не использует: обмен идёт через файловую систему,
а внешняя синхронизация (rsync/SSH) настраивается отдельно.

## VPN

### TUN-режим

WireGuard, Tailscale, OpenVPN и большинство VPN-клиентов работают в
TUN-режиме: приложение создаёт сетевой интерфейс, и весь трафик до
peer-нод идёт через него прозрачно. Настройка `outbound.http.proxy` **не
нужна**.

Проверка:

```bash
ip route get <peer-ip>
curl -v https://<peer-host>/api
```

Если peer-нода доступна только по имени, убедитесь, что DNS внутри VPN
резолвит это имя. `base_url` ноды должен быть доступен peer'ам (для
входящих соединений), а не только самой ноде.

### Proxy-mode VPN

Некоторые клиенты (например, HAPP в режиме прокси) не создают TUN, а
поднимают локальный HTTP/SOCKS-порт. В этом случае используйте обычную
настройку прокси:

```yaml
outbound:
  http:
    proxy: "socks5://127.0.0.1:1080"
```

### VPN и reverse proxy

VPN не заменяет reverse proxy для входящих клиентов. Если API ноды
опубликован через nginx:

- `node.base_url` должен указывать на публичный адрес;
- `rate.trust_proxy_headers: true` позволяет брать IP из `X-Real-IP` /
  `X-Forwarded-For`;
- порт API не должен быть доступен напрямую, иначе заголовок можно подделать.

Forward proxy (`outbound.http.proxy`) на входящие запросы не влияет.

## fmclient

`fmclient` использует тот же формат прокси. Настройка хранится в
`data/fmclient.config.json` с правами `0600`:

```bash
fmclient proxy set --url socks5://127.0.0.1:1080 \
  --username fmuser --password secret

fmclient proxy show
fmclient proxy show --json
fmclient proxy clear
```

`proxy show` не печатает пароль. Для разовых запусков можно использовать
переменные окружения (они имеют приоритет над файлом):

```bash
FMCLIENT_PROXY=http://127.0.0.1:3128 \
FMCLIENT_PROXY_USERNAME=fmuser \
FMCLIENT_PROXY_PASSWORD=secret \
fmclient send_receive
```

Прокси применяется ко всем API-запросам `fmclient`: policy, send_receive,
client synchronize, refill, merge, вложения. `--secure` продолжает управлять
проверкой TLS-сертификата.

## Диагностика

Проверить HTTP-прокси:

```bash
curl -v -x http://127.0.0.1:3128 https://peer.example/api
```

Проверить SOCKS5 с удалённым DNS:

```bash
curl -v --socks5-hostname 127.0.0.1:1080 https://peer.example/api
```

В логе ноды при старте появляется строка вида:

```text
outbound HTTP proxy: http://127.0.0.1:3128
```

Пароль в лог не попадает. Неверная схема, пустой host или кривой порт
приводят к ошибке запуска с указанием `outbound.http.proxy`.

## Безопасность

- Пароль прокси хранится в `config.yaml`/`fmclient.config.json` в открытом
  виде; ограничьте права (`0600`).
- Не передавайте пароль в командной строке на общем хосте: он виден в
  `ps`. Для `fmclient` используйте файл или `FMCLIENT_PROXY_PASSWORD`.
- Прокси не заменяет подписи/JWE: трафик узлов по-прежнему аутентифицируется
  ключами, даже если TLS-сертификат прокси/пира самоподписанный.
