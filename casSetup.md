## casSetup ⇒ <code>promise</code>
<p>Calls cas server and returns the results(async)</p>

**Returns**: <code>promise</code> - <p>returns an object {session: xxx, servers: yyy}</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| logonPayload | <code>object</code> | <p>if not null function logs on to Viya with this payload</p> |

## Notes

The returned object is 
```
{
  session: session object,
  servers: servers object
}

These objects are standard raf objects. See restaf documentation for details.