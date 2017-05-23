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
- JLIFF schema 0.9.3 restructures `subunit` to model constraints on `segment` versus `ignorable` subunits. See [note 1](#note-1).
- Compatible to [XLIFF 2.0](https://docs.oasis-open.org/xliff/xliff-core/v2.0/os/xliff-core-v2.0-os.html).

### Note 1

Reject `"canResegment"` property when subunit is ignorable (i.e. `"type": "ignorable"`), by using different property constraints for segment versus ignorable. JLIFF schema 0.9.3 uses a `"type"` property (instead of a boolean `"segment"`) with optional `"segment"` value when this subunit is a segment and a required `"ignorable"` value when this subunit is ignorable:

```{.json}
"subunit": {
  "type": "object",
  "oneOf": [
    {
      "properties": {
        "type": { "type": "string", "default": "segment", "enum": [ "segment" ] },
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
        "type": { "type": "string", "enum": ["ignorable"] },
        "source": { "$ref": "#/definitions/elements" },
        "target": { "$ref": "#/definitions/elements" }
      },
      "additionalProperties": false,
      "required": [ "type", "source" ]
    }
  ]
},
```
See 0.9.3 JLIFF schema and updated examples.

### Note 2

To wrap `"srcLang"` and `"trgLang"` in an outer object of `"subunit"`, perhaps we can add these two properties to the `"unit"` object that envelopes `"subunits"`?

```
{
    "id": "fl",
    "version": "1.0",
    "units": [
        {
            "id": "u1",
            "originalData": {
                "d1": "[C1/]",
                "d2": "[C2]",
                "d3": "[/C2]"
            },
            "srcLang": "EN",
            "trgLang": "FR",
            "subunits": [
                {
                    "type": "segment",
                    "state": "translated",
                    "canResegment": false,
                    "source": [
                        { "id": "c1", "kind": "ph", "dataRef": "d1" },
                        { "text": " Hello " }
                    ],
                    "target": [
                        { "id": "c1", "kind": "ph", "dataRef": "d1" },
                        { "text": " Bonjour " }
                    ]
                },
                {
                    "type": "ignorable",
                    "source": [
                       { "text": ".  " }
                    ]
                }
            ]
        }
    ]
}
```

Schema:
```
    "unit": {
      "type": "object",
      "properties": {
        "id": { "type": "string" },
        "name": { "type": "string" },
        "canResegment": { "type": "boolean", "default": "false" },
        "translate": { "type": "boolean", "default": "false" },
        "srcLang": { "type": "string" },
        "trgLang": { "type": "string" },
        "srcDir": { "$ref": "#/definitions/dir" },
        "trgDir": { "$ref": "#/definitions/dir" },
        "type": { "$ref": "#/definitions/type" },
        "notes": { "$ref": "#/definitions/notes" },
        "subunits": { "$ref": "#/definitions/subunits" },
        "originalData": { "$ref": "#/definitions/originalData" },
        "metadata": { "$ref": "#/definitions/metaData" }
      },
      "additionalProperties": false,
      "required": [ "id" ]
    },
```
See 0.9.3 JLIFF schema and updated examples.