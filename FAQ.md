**Q: I want to use Babel in my project, using your module I get `only one instance of babel/polyfill is allowed`**

A: Use this:

```javascript
require('telegram-api/build');
```