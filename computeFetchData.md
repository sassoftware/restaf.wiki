## computeFetchData ⇒ <code>promise</code>
<p>Fetch data from a SAS Table</p>

**Returns**: <code>promise</code> - <ul>
<li>{columns: <columnames>, rows: <data for rows> , scrollOptions: <available scroll directions>}</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| computeSummary | <code>object</code> | <p>Summary object created by computeSummary method</p>
|
| table | <code>string</code> | <p>name of the table</p> |
| scroll | <code>string</code> | <p>direction - null(to get first set)|next|prev|first|last</p>