## casActionRun ⇒ <code>promise</code>
<p>Calls cas server and returns the results(async)</p>

**Returns**: <code>promise</code> - <p>returns results from cas</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| session | <code>object</code> | <p>cas session</p> |
| parameters | <code>object</code> | <p>parameters for the action</p> |

**Example**
```js
async function test_casAction () {
 let {session} = await restaflib.casSetup(store);
 // run fetch action
 let p  =
   { action: 'table.fetch',
     data  : { table: { caslib: 'public', name: 'cars' } }
   };
 let casResults = await restaflib.casActionRun(store, session, p);
 print.object(casResults.tables.Fetch, 'Fetched Table');
 await store.apiCall(session.links('delete'));
 }
```