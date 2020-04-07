## masDescribe ⇒ <code>object</code>
<p>Score using MAS</p>

**Returns**: <code>object</code> - <ul>
<li>returns object with input variables</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| masControl | <code>object</code> | <p>object from masSetup</p> |
| modelName | <code>string</code> | <p>name of model to be executed</p> |
| stepName | <code>string</code> | <p>if not specified it will default to the first step</p> |

**Example**
```js
async function example (models, payload) {
  await store.logon(payload);
let masControl = await restaflib.masSetup(store, models);
let inp = restaflib.masDescribe(masControl, models[0], 'score');
print.object(inp, 'describe for score model');
inp = inp.map((n) => {
  n.value = someValue;
  return n;
});
print.object(inp, 'updated input for score model');
let result = await restaflib.masRun (store, masControl, models[0], inp, 'score');
print.object(result, 'scoring result');
}
```