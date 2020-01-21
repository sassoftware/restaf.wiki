## computeFetchData ⇒ <code>promise</code>
<p>Fetch data from a SAS Table</p>

**Returns**: <code>promise</code> - <ul>
<li>{columns: <columnames>, rows: <data for rows> , scrollOptions: <available scroll directions>}</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| computeSummary | <code>object</code> | <p>Summary object created by computeSummary method</p>|
| table | <code>string</code> | <p>name of the table</p> |
| scroll | <code>string</code> | <p>direction - valid values are next,prev, last, first, null</p>|

## Examples

See [this](https://github.com/sassoftware/restaf/wiki/Rapid-Viya-Application-Development:--Compute-Service-made-easy) for details on how to use this function and related functions to execute code in a compute server.