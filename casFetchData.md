## casFetchData ⇒ <code>promise</code>
<p>Fetch rows from cas Tables</p>

**Returns**: <code>promise</code> - <p>returns data and data for scrolling.</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| session | <code>object</code> | <p>cas session</p> |
| payload | <code>object</code> | <p>info to read data</p> |

**Example**
```js
async function test_casFetchData () {
   let {session} = await casSetup(store);
   let payload = {
    from  : 1,
    count : 20,
    format: true,
    table : {caslib: 'Public', name: 'cars'}
   };

  let result = await restaflib.casFetchData(store, session, payload);
  console.log(result.data.schema);
  console.log('The next start is at:' + result.pagination.next.from);
  console.log(result.data.rows[0].toString());

  while (result.pagination.next.from !== -1) {
    console.log('The start is at: ' + result.pagination.next.from);
    result = await restaflib.casFetchData(store, session, result.pagination.next);
    console.log('The next start is at:' + result.pagination.next.from);
    console.log(result.data.rows[0].toString());
  };
  console.log('--------------------------------------- scroll backwards');

  while (result.pagination.prev.from !== -1) {
    console.log('The start is at: ' + result.pagination.prev.from);
    result = await restaflib.casFetchData(store, session, result.pagination.prev);
    console.log('The previous start is at: ' +  result.pagination.prev.from);
    console.log(result.data.rows[0].toString());
  };

  await store.apiCall(session.links('delete'));
}
```