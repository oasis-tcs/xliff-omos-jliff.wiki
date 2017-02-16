JLIFF Schema
============

Instructions
------------

Copy-paste jliff-schema-V.json and one of the JSON examples into an online JSON schema validator, see the suggested list below.

JSON Schema Validators
----------------------

Suggested list of third-party online JSON Schema validators:

<http://jsonschemalint.com/#/version/draft-04/markup/json>

<http://json-schema-validator.herokuapp.com> (based on <https://github.com/daveclayton/json-schema-validator>)

<http://www.jsonschemavalidator.net>

Work in progress
----------------

- JLIFF JSON Schema constraints review.
- Perhaps add [`"additionalProperties": false`](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.18) to each JSON object type that is defined to restrict the properties to only those that may appear.
- Add default values where necessary using the [`default` schema keyword](http://json-schema.org/latest/json-schema-validation.html#rfc.section.6.2).
- More examples with comparable XLIFF 2.0 examples would be nice.
- Address the question of modularity and how XLIFF modules and extensibility work in JLIFF (see [[Extensibility-and-Modularity]]), 0.9.2 adds `"metadata"` to `unit`, `subunit`, and `group`. There are two ways to make these three types extensible: 1) `"additionalProperties": true` which has no constraints on what can be added, or 2) add specific properties with their types such as modules.
- Restructure `subunit` to include constraints on `segment` versus `ignorable` subunits: occurrence of `canResegment` property is valid only with `segment: true`. See [note 1](#note-1).

### Note 1

Reject `"canResegment"` property when `"segment": false` (i.e. ignorable) in `subunit` 0.9.2 JLIFF schema:

```{.json}
"subunit": {
  "type": "object",
  "properties": {
    "segment": { "type": "boolean", "default": "true" },
    "canResegment": { "type": "boolean", "default": "false" },
    "state": { "type": "string", "enum": [ "initial", "translated", "reviewed", "final" ], "default": "initial" },
    "source": { "$ref": "#/definitions/elements" },
    "target": { "$ref": "#/definitions/elements" }
  },
  "additionalProperties": false,
  "required": [ "source" ]
},
``` 

by using different property constraints for `"segment": true` (which is the default, when omitted) versus `"segment": false`:

```{.json}
"subunit": {
  "type": "object",
  "oneOf": [
    {
      "properties": {
        "segment": { "type": "boolean", "default": "true", "enum": [ true ] },
        "canResegment": { "type": "boolean" },
        "state": { "type": "string", "enum": [ "initial", "translated", "reviewed", "final" ], "default": "initial" },
        "source": { "$ref": "#/definitions/elements" },
        "target": { "$ref": "#/definitions/elements" }
      },
      "additionalProperties": false,
      "required": [ "source" ]
    },
    {
      "properties": {
        "segment": { "type": "boolean", "enum": [ false ] },
        "state": { "type": "string", "enum": [ "initial", "translated", "reviewed", "final" ], "default": "initial" },
        "source": { "$ref": "#/definitions/elements" },
        "target": { "$ref": "#/definitions/elements" }
      },
      "additionalProperties": false,
      "required": [ "segment", "source" ]
    }
  ]
},
```
Perhaps consider property `"ignorable": true` instead of an explicit `"segment": false`? Seems more clear in the meaning conveyed.