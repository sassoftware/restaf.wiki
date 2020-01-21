<a name="module_findReport"></a>

## findReport ⇒ <code>object</code>
<p>Search for a named report(async)</p>

**Returns**: <code>object</code> - <ul>
<li>either null or rafObject for the report</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| name | <code>string</code> | <p>name of the VA report</p> |

## Notes
To use this function you must have done this at some point earlier in your code

```
let {reports} = await store.addServices('reports');
```

