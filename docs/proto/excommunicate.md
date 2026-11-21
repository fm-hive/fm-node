# EXCOMMUNICATE - отключение узла

1. Узел может быть отключен от сети, если участники с этого узла нарушают правила сети.
    1. Заявка на отключение это специальное сообщение, в котором должны быть указаны причины для отключения.
    1. Заявку на отключение может подать любой узел в группу `совет администраторов`.
    1. Если заявка набирает `кол-во голосов для решения`, решение вступает в силу:
        1. Узел переводится в `read-only` на `кол-во дней read-only`.
        1. На время действия `read-only` узел может участвовать в обсуждении в группе `совета администраторов`.
        1. По истечении времени `read-only`, если другие узлы не сняли голоса с заявки, узел удаляется из нод-листов.

Время фаз отсчитывается от **серверного** времени получения заявки (timestamp
сообщения), а не от поля `date` внутри `data`, — так фаза совпадает на ноде и в
клиентах.

```
# Обвинительное сообщение:
{
  type => 'echomail',
  data => {
    echo => 'admin_council',
    from => ':1',
    to => 'all',
    timestamp => 1414535735,
    proto => 'excommunicate',
    type => 'poster',
    protoAddress => ':2',
    message => 'text',
    variants => ['excommunicate', 'read-only'],
    attachments => [{ message }, { message }, { photo }],
    messageId => 'asdf_:1_all_1414535735_0'
  },
  jws => 'подпись data',
},

# голос за обвинение:
{
  type => 'echomail',
  data => {
    echo => 'admin_council',
    from => ':3',
    to => 'all',
    timestamp => 1414535735,
    proto => 'excommunicate',
    protoAddress => ':2',
    type => 'vote',
    vote => 'excommunicate',
    message => 'text',
    attachments => [{ message }, { message }, { photo }],
    originalMessageId => 'asdf_:1_all_1414535735_0'
    messageId => 'asdf_:3_all_1414535735_0'
  },
  jws => 'подпись data',
},
```

```
# TODO сообщение о неуспехе голосвания
{
    type => 'echomail',
    data => {
        "proto": "vote",
        "type": "result",
        "from": "0:1:0", # нода рассылает от себя
        "to": "all",
        "result": "fail",
        "poster_message": "...", # message из заявки на голосование
        "message": "Not enough voters",
        "signature": "...",
        "date": "2000-01-01T23:23:23+03:00", # MSK timezone
    },
    jws => 'подпись data',
}

# сообщение об успехе голосвания
{
    type => 'echomail',
    data => {
        "proto": "vote",
        "type": "result",
        "from": "0:1:0",
        "to": "all",
        "result": "success",
        "variant": "variant1",
        "message": "...",
        "signature": "...",
        "date": "2000-01-01T23:23:23+03:00", # MSK timezone
    },
    jws => 'подпись data',
}

```

## Отзыв запроса (cancel)

Автор постера может отозвать своё предложение об исключении до завершения голосования. Отправляется сообщение типа `cancel`:

```
{
    type => 'excommunicate',
    data => {
        proto => 'excommunicate',
        type => 'cancel',
        from => ':0:1',       // должен совпадать с автором постера
        message => '...',     // текст оригинального постера
        date => 'ISO8601',
        echo => 'echo_name',
    },
    jws => 'подпись data',
}
```

**Условия:**
- Только автор постера может отозвать
- Только пока голосование не завершено
- Нода генерирует `result` с `result: "cancelled"`



## Связь с rate_limit

При повторных нарушениях `rate_limit` (после warn, punishment и read-only во
всех эхо-группах пользователя) узел публикует в `Network news` уведомление о
том, что следующим шагом является исключение через обычный flow: предложение
(excommunicate poster) в `Admin council` и голосование узлов. Автоматически
предложение не создаётся — его вносит администратор узла.
