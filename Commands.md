Commands
========

You can listen on incoming command requests using the `command` method of bot.

Commands have two syntaxes:

* Simple -> /command
* Groups -> /command@BotUserName (e.g. /start@JavaScriptBot)

Using the `command` method, we listen on both, and we strip the `@BotUserName` part, so when listening on command messages, you can make sure you always get the first syntax.

```javascript
bot.command('say', message => {
  bot.send(new Message().text(message.text.slice(4)).to(message.chat.id));
});

// /say Hi => Hi
// /say@JavaScriptBot => Hi
```

You can listen on `command-notfound` event of bot to get notified about commands which you are not accepting. Please note that it's a good practice not to spam groups about commands you don't support, so we suggest you don't sends messages like "Command Not Found!" to groups.

To do this, you should now that groups have negative `chat.id`s, so you can detect if the message is coming from a group or not, see this:

```javascript
bot.on('command-notfound', message => {
  if (message.chat.id > 0) {
    bot.send(new Message().text('Command not found').to(message.chat.id));
  }
});
```