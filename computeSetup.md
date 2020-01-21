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

### Examples

The session object is an opaque raf object that can be used with restaf and restaflib functions.

See [this](https://github.com/sassoftware/restaf/wiki/Rapid-Viya-Application-Development:--Compute-Service-made-easy) for details on how to use this function and related functions to execute code in a compute server.