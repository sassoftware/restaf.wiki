## caslScore ⇒ <code>promise</code>
<p>Score data in casl</p>

**Returns**: <code>promise</code> - <p>returns the scores as an object</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| session | <code>object</code> | <p>cas session</p> |
| scenario | <code>object</code> | <p>scenario values</p> |

The scenario is the same schema as the inputs for scoring.
```
[{name: varname1, value: value1} ,...]
```
The result has the same form as the outputs for scoring.

## Example

See [this](https://github.com/sassoftware/restaf/blob/gen2/packages/examples/caslScore.js) for a complete example.

Also see [this](https://github.com/sassoftware/restaf/wiki/Rapid-Viya-Application-Development:--Scoring-in-the-Cas-Server) for details on the different scoring scenarios.