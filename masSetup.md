## masSetup ⇒ <code>object</code>
<p>setup access to MAS</p>

**Returns**: <code>object</code> - <ul>
<li>masControl used in masRun</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| models | <code>object</code> | <p>an array of model names</p> |
| logonPayload | <code>object</code> | <p>null or restaf logon payload</p> |

**Example**
```js
let masControl = await masSetup(store, ['modelA', 'modelB'], null);
```