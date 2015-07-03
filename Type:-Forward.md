Forward
=======
Forwards a message using [forwardMessage](https://core.telegram.org/bots/api#forwardmessage).

Here is the chainable method equivalent of each option:

* **to** => chat_id
* **from** => from_chat_id
* **message** => message_id

```javascript
new Forward().from(chat.id).message(message_id).to(another_chat.id);
```