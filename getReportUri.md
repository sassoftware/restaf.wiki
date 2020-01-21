## getReportUri ⇒ <code>promise</code>
<p>Generate url for report(async)</p>

**Returns**: <code>promise</code> - <p>url for the report</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| name | <code>string</code> | <p>name of report</p> |

## Notes
To use this function you must have done this at some point earlier in your code

```
let {reports} = await store.addServices('reports');
```

