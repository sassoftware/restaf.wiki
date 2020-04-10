# Useful configuration tips

TLS support
- If your Viya server still has the self-signed certificate the use this option with store.initStore

```js
let store = restaf.initStore({rejectUnauthorized: false});
```


