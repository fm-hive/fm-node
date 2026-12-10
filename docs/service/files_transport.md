# Файловый транспорт

`outbound.transport: files` обменивается пакетами между узлами через файловую
систему вместо HTTP. Локальный HTTP API при этом может оставаться включённым
для клиентов.

## Режимы

### outbox (по умолчанию)

```yaml
outbound:
  transport: files
  files:
    dir: "/srv/fm/node1"
    grouping: "month"
    scan_interval: 1
```

Узел записывает пакет в `<protocol_value>/outbox/<адрес-получателя>/<группа>.json`.
Внешний инструмент синхронизации (rsync/cron) должен перенести его в
`<dir>/inbox/` целевого узла. Файлы с существующим рядом `.lck` нельзя трогать
инструменту синхронизации: блокировка защищает недописанный пакет (#218).

### direct (общая файловая система)

```yaml
outbound:
  transport: files
  files:
    dir: "/srv/fm/node1"
    grouping: "month"
    scan_interval: 1
    direct: true
```

В режиме direct пакет пишется сразу в `<peer-protocol-value>/inbox`; внешняя
синхронизация не нужна, если все узлы используют общую файловую систему
(локальный тестовый стенд). Каждый узел объявляет свой `files.dir` как
`protocol_value` в HELLO и при обмене merge.

`file://`-адрес приглашения запускает merge через файлы; query содержит
pubkey/address пира из `fmadmin qr url`:

```bash
(cd node2 && Q=$(./fmadmin qr url); Q=${Q#*\?})
cd node1
./fmadmin merge "file:///srv/fm/node2?$Q"
```

Подписанный control-запрос несёт `sender_address` и `sender_protocol_value`,
поэтому получатель может записать ответ в inbox инициатора, не зная его
заранее.

## Проверенные сценарии

На стенде из двух узлов: HELLO, merge с переназначением адресов, echomail,
netmail и распространение NEW_ECHO/списка эх. Скрипты пятиузлового стенда
переключают весь стенд командой `FM_TRANSPORT=files ./reset_nodes.sh`.

## Возможные улучшения

- полноценный формат приглашения `files://` и QR-код (сейчас QR отдаёт
  HTTP app URL);
- встроенный демон локальной синхронизации для режима outbox вместо внешнего
  rsync;
- отдельный переключатель node-to-node listener'а, чтобы узлы только на files
  не держали HTTP;
- per-node интервал сканера и метрики очереди/backlog в `status`.

## Прокси и VPN

Files transport не использует HTTP-прокси `outbound.http.proxy`: пакеты
пишутся в файловую систему, а внешняя синхронизация выполняется отдельно
(rsync/SSH). Если синхронизация идёт через сеть, настройте прокси/VPN для
самого rsync/SSH, а не для ноды. См. [Прокси и VPN](proxy.md).
