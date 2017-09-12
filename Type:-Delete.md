Delete
=======

Remove a [Message](https://core.telegram.org/bots/api#deletemessage).

Here is the chainable method equivalent of each option:

* **from** => chat_id
* **message** => message_id

```javascript
new Delete()
    .from(chat.id)
    .message(message.id)
```

```javascript
const delete = new Delete().from(chat.id).message(message.id);

bot.send(delete);
```