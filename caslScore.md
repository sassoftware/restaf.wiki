## caslScore ⇒ <code>promise</code>
<p>Score data in casl</p>

**Returns**: <code>promise</code> - <p>returns the scores as an object</p>

| Param | Type | Description |
| --- | --- | --- |
| store | <code>object</code> | <p>restaf store</p> |
| session | <code>object</code> | <p>cas session</p> |
| scenario | <code>object</code> | <p>scenario values</p> |


The result will also be a simple object 

### Scenario

This function can handle the following deployments of the model

1.  Model is published to a CAS destination
2.  Model code is datastep code stored in a modelTable(sashdat)
3.  Model code is in an astore stored in a sashdat.

The form of scenario depends on where the model is stored and its form.
```
{
let scenario = {                                                                    /* (3) */
            modelName: 'model name if published to CAS destination else ignored',
            model    : { caslib: 'model caslib' name: 'model/sashdat name' },
            scenario : {
                var1: 4.3,
                var2: 20,
                ...
        };
```
## Example
See [this](https://github.com/sassoftware/restaf/wiki/Rapid-Viya-Application-Development:--Scoring-in-the-Cas-Server) for details on the different scoring scenarios 

