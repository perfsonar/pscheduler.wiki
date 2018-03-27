
This page covers test specifications because they're the most involved, but the same techniques apply to everything.

# Why Schemas Need to Evolve

Say there's a test specification that starts life looking like this:

```
{
    "old-thing": "foo"
}
```

Time passes and one of the tools adds a feature that needs to become part of the test.  The parameter for that feature might be called `new-thing`:

```
{
    "old-thing": "foo",
    "new-thing": "bar"
}
```

Older versions of the plugin can't simply ignore the extra parameters.  For one, their JSON validators don't recognize the `new-thing` parameter and will treat with the same lack of validity as, say, `ham-sandwich`.  For another, the submitter of a task will expect the plugin(s) to do whatever the new parameter directs.  The only way to make sure the parameter is universally-accepted is to upgrade every instance of the plugin on the planet before it is used, which is not a practical alternative.

# Schema Numbering

The way to make sure a given installation of pScheduler can handle changes to task specifications is to give each revision a number.  This number is called a _schema number_ and is, by convention, represented in JSON as a numeric pair called `schema`.  The `schema` begins with `1` and is incremented each time the specification changes.  To simplify the creation of JSON for the large number of items in the system that are unlikely to ever change, anything missing a `schema` is assumed to have a `schema` of `1`.

Note that objects nested within the JSON may have different schemas:
```
{   
    "schema": 1,
    "test": {
        "type": "mytest",
        "spec": {
            "schema": 2,
            "old-thing": "foo",
            "new-thing": "bar"
        }
    }
}
```
This is usually done an outer object, such as the task specification above, has sections such as `spec` which can contain any valid JSON and other parts of the system such as plugins are used to validate them. 

# Development Practices for Handling Multiple Schemas

## Validation

```
{
    ...
    "MyTaskSpecification_V1": {
        "type": "object",
        "properties": {
            "schema": { "type": "integer", "enum": [ 1 ] }
            "old-thing": { "$ref": "#/pScheduler/String" }
        },
        "required": [ "old-thing" ]
    },
    "MyTaskSpecification_V2": {
        "type": "object",
        "properties": {
            "schema": { "type": "integer", "enum": [ 2 ] }
            "old-thing": { "$ref": "#/pScheduler/String" },
            "new-thing": { "$ref": "#/pScheduler/String" }
        },
        "required": [ "schema", "old-thing", "new-thing" ]
    },
    "MyTaskSpecification": {
        "anyOf": [
            { "$ref": "#/pScheduler/MyTaskSpecification_V1" },
            { "$ref": "#/pScheduler/MyTaskSpecification_V2" }
            ]
        },
    ...
}
```