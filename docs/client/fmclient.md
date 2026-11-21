# fmclient

`fmclient` — консольный клиент сети FM. Он хранит сообщения, эхи, netmail и локальные блоги в `data/fmclient.db`, а приватный ключ — в `data/fmclient.key` (режим `0600`).

## Регистрация

```bash
./fmclient init --node 'https://node.example/app?pubkey=...&address=%3A0%3A0' --name 'My name'
```

`--node` принимает app/API URL или QR-приглашение. Приглашение может содержать `pubkey`, `address` и `voucher`. По умолчанию TLS-сертификат узла не проверяется (узлы часто используют самоподписанные сертификаты); для проверки сертификата добавьте `--secure`.

При смене политики:

```bash
fmclient policy show          # cached account and accepted policy metadata
fmclient policy fetch --json  # download the current node policy
fmclient policy accept
```

`policy show` and `identity --json` include `network_name` — the accepted
policy's `net_name` (fallback `FM` for old policies).

## Чтение и отправка

```bash
fmclient show echoes --page-number 1 --page-size 20
fmclient show messages Newcomers --json
fmclient show messages --all --json   # все сообщения из локальной БД
fmclient show netmail --json
fmclient show netmail --folder inbox --json
fmclient show outbox --json
fmclient subscribe Newcomers
fmclient post Newcomers --subject 'Hello' --body 'Text'
fmclient send_receive
```

Netmail можно раскладывать по папкам (`inbox`, `outbox`, `sent`, `deleted` и
пользовательские папки):

```bash
fmclient netmail folder list --json
fmclient netmail folder create Archive
fmclient netmail move <message-id> Archive
fmclient netmail delete <message-id>
fmclient netmail restore <message-id>
```

Локальная отметка прочтения:

```bash
fmclient mark-read <message-id>
fmclient mark-read --echo Newcomers --timestamp 1793034877
```

Пагинация начинается с 1. Поддерживаются `--page-number`/`--page_number` и `--page-size`/`--page_size`. `post` и `netmail send` только ставят сообщение в локальную очередь; отправка происходит в `send_receive`.

Netmail шифруется ключом получателя. Если ключа нет:

```bash
fmclient pubkey request :0:2
fmclient send_receive   # запрос уйдёт, ответ придёт следующим sync
fmclient pubkey list    # локально сохранённые ключи (address, thumbprint, key)
fmclient pubkey list --json
```

После получения ключа:

```bash
fmclient netmail send --to :0:2 --subject 'Hi' --body 'Secret'
fmclient send_receive
```

## Локальные блоги

Блоги и посты не отправляются в сеть (как в fm-app):

```bash
fmclient create blog Notes --description 'My notes'
fmclient blog post Notes --title 'First' --body 'Text'
fmclient show blogs
fmclient show blog Notes
```

## Протоколы

Все протоколы ставятся в очередь и отправляются через `send_receive`:

```bash
# vote (poster / vote / retract)
fmclient vote create --echo Newcomers --question 'Question?' --variants 'yes,no'
fmclient vote cast Newcomers <poster-message-id> yes
fmclient vote retract Newcomers <poster-message-id>

# election
fmclient election create --echo Newcomers --question 'Elect moderator' --target Newcomers
fmclient election vote Newcomers <candidate-address>
fmclient election retract Newcomers

# appeal
fmclient appeal create --echo 'Admin council' --poster <punishment-id> --punishment-echo <echo> --target <address> --moderator <moderator> --question 'Reason'
fmclient appeal vote --echo 'Admin council' --poster <poster> --variant annul

# change_policy
fmclient change-policy propose --echo 'Admin council' --file policy.json --all-chunks-only
fmclient change-policy vote --echo 'Admin council' --poster <poster> --variant accept

# merge: invite URL is the QR URL of the peer
fmclient merge initiate 'https://peer.example/app?pubkey=...&address=%3A0%3A1'
fmclient merge vote --echo 'Admin council' --state-key <key> --phase 1 --chunk-index 0 --poster <poster> --variant A

# excommunicate / remove_echo
fmclient excommunicate create --echo 'Admin council' --target :0:2 --question 'Reason'
fmclient excommunicate vote --echo 'Admin council' --target :0:2 --poster <poster> --variant excommunicate
fmclient remove-echo propose --echo 'Moderators council' --target OldEcho --question 'Reason'

# refill
fmclient refill request Newcomers --before 2026-01-01
fmclient refill respond Newcomers --to :0:2 --before 2026-01-01
```

Для нестандартных/новых протоколов есть raw-команда:

```bash
fmclient protocol send --type vote --echo Newcomers --file message.json
```

JSON должен содержать `proto`; поля `from`, `to`, `timestamp`, `echo_name` добавляются автоматически, если их нет.

## Приглашения и настройки

```bash
fmclient identity                 # кто я и права (JSON)
fmclient invite                   # invite URL для другого клиента
fmclient settings show
```

## Импорт/экспорт настроек

Формат совместим с экспортом настроек fm-app (`type: "fm_settings"`,
`version: "1.0"`). Экспорт можно импортировать в fm-app, а файл из fm-app —
в fmclient:

```bash
fmclient settings export --output fm-settings.json
fmclient settings import fm-settings.json
fmclient settings import fm-full-export.json --node http://localhost:8444/app
# если в полном экспорте зашифрован приватный ключ, пароль будет запрошен
# в терминале; для неинтерактивного запуска передайте --password '123'
fmclient settings show
```

`settings export` записывает `data`, `nodePublicKey`, `timestamp` и `type`.
`settings import` принимает как отдельный экспорт настроек fm-app, так и
полный экспорт (`fm-full-export...json`) с верхнеуровневым объектом `settings`;
во втором случае также подхватываются ключи (`--password`), `keys.nodePublicKey`,
подписки из `subscriptions`/`structure.echoes`, папки netmail и блоги. Для
полного экспорта укажите `--node` (app/API URL), если в файле нет `appUrl`. Недостающие
разделы настроек дополняются настройками по умолчанию и сохраняются в
`data/fmclient.db`. Импортированные
`userProfile.tagline` и `userProfile.showTearline` применяются к новым
эхопочтовым сообщениям и netmail.

Поддерживаются также команды `fmclient export-settings` и
`fmclient import-settings`.

## Создание эх

```bash
fmclient create echo Local --local --description 'Local echo'
fmclient create echo Network --with-rules --rules rules.json --description 'Network echo'
fmclient create echo Council --network --rules rules.json
```

`--local` вызывает `create_local_echo`; `--with-rules`/`--network` — `create_echo_with_rules` (сетевой совет/голосование).

## Где лежат данные

- `data/fmclient.db` — SQLite: аккаунт, эхи, сообщения, outbox, ACK-и, кэш ключей, блоги.
- `data/fmclient.key` — Ed25519 ключ, `0600`.

Резервная копия — оба файла.
