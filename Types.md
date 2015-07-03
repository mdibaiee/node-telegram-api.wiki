Types
=====

Message types simplify usage of methods.

All types accept Telegram API defined properties in their constructor, and have equivalent chainable methods to set those properties. You can also use `setProperties` to set the properties using the official names.

```javascript
const msg = new Message({chat_id: 9999, text: 'folan'});
const msg = new Message().to(9999).text('folan');

msg.setProperties({text: 'Test'}); // by default, properties are extended by the provided object
console.log(msg.getProperties()); // {chat_id: 9999, text: 'Test'}

msg.setProperties({text: 'folan'}, false); // Replaces the properties object with the provided argument
console.log(msg.getProperties()); // {text: 'folan'}
```

* [Message](/mdibaiee/node-telegram-api/wiki/Type:-Message)
* [Forward](/mdibaiee/node-telegram-api/wiki/Type:-Forward)
* [Question](/mdibaiee/node-telegram-api/wiki/Type:-Question)
* [File](/mdibaiee/node-telegram-api/wiki/Type:-File)
* [BulkMessage](/mdibaiee/node-telegram-api/wiki/Type:-BulkMessage)
* [Keyboard](/mdibaiee/node-telegram-api/wiki/Type:-Keyboard)