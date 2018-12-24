Bot
===

I've tried to keep the API as simple as possible, still, if you have any suggestions about simplifying the API, please fill an issue. We're still in beta and changing API is kinda natural at this stage.

This section is for the base module API. Each type has it's own documentation which can be found in the [Types](Types) section.

-------

#### Bot

The class used to create new bots, it takes a single argument, an `options` object.

```javascript
new Bot({
  token: '123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11',
  update: {
    timeout: 20,
    offset: 0,
    limit: 100
  }
});
```

The update property is the object send to [`getUpdates`](https://core.telegram.org/bots/api#getupdates) method.

-----

##### Methods

###### start

Gets information about the bot and then either

* If no arguments are passed, starts polling updates from API
* or sets a webhook as defined by the first parameter and listens for updates

Emits an `update` event after getting updates with the [`Update`](https://core.telegram.org/bots/api#update) response from server.

```javascript
bot.start(); // long-polling

// webhooks
bot.start({
  url: 'myserver.com', // HTTPS url to listen on POST requests coming from the Telegram API
  port: 443,
  server: {}, // The object passed to https.createServer
});
```

See [`webhook.js`](https://github.com/mdibaiee/node-telegram-api/blob/master/lib/webhook.js) and [`poll.js`](https://github.com/mdibaiee/node-telegram-api/blob/master/lib/poll.js) for more info about them.

-----

###### get

Listens on specific message matching the pattern which can be an string or a regexp.

In case of an string, the message should "start" with the string, that is, the string is converted to
`new RegExp('^' + string)`.

```javascript
// Match messages containing mentions

bot.get(/@\w+/, message => {
  console.log(message);
});
```

The argument passed to callback is a [Message](https://core.telegram.org/bots/api#message).

-----

###### command

Listens on a command call.

Commands start with `/`, but you should not include it.

```javascript
// Gets called on /test or /test@BotUserName in groups

bot.command('test', message => {
  console.log(message);
});
```

-----

###### send

Sends a message.

```javascript
const msg = new Message().to(chatId).text('Yo');
bot.send(msg);
```

###### stop

Stops the bot from listening on updates / closes webserver in case of webhooks.

```javascript
bot.stop();
```

-----

##### Properties

###### api

Each bot has an `api` property which gives direct access to Telegram API methods.

The `api` property is actually an [`API`](https://github.com/mdibaiee/node-telegram-api/blob/master/lib/api.js) instance.

```javascript
bot.api.sendChatAction({chat_id: 999, action: 'typing'});
```

-----

##### Events

###### update

The update event is emitted whenever there is a response to `getUpdate`.

```javascript
bot.on('update', update => {
  if (update.message.audio) {
    console.log('Got an audio from the user!');
  }
});
```

###### error (since 2.0.0)

The error event is emitted whenever an error happens during polling, sending a message or processing messages.

```javascript
bot.on('error', e => console.error(e));
```