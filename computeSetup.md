## computeSetup ⇒ <code>promise</code>
<p>Setup access to compute service</p>

**Returns**: <code>promise</code> - <ul>
<li>returns a compute session</li>
</ul>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| contextName | <code>string</code> | <p>name of the context( if null the first context in the list is used)</p> |
| payload | <code>object</code> | <p>logon payload - If null assumes that logon was done earlier.</p> |

### Notes

The session object is an opaque raf object that can be used with restaf and restaflib functions.