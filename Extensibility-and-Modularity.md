This page attempts to explore issues related to modularity and extensibility in JLIFF.

XLIFF 2.0 supports three major extension mechanisms:
* Use of the [Metadata Module](https://docs.oasis-open.org/xliff/xliff-core/v2.0/os/xliff-core-v2.0-os.html#metadata_module) in some places.
* Use of custom attributes in their own namespaces.
* Use of additional, potentially custom modules in defined locations.

## Metadata module
* This is a work in progress *

The [metadata module](https://docs.oasis-open.org/xliff/xliff-core/v2.0/os/xliff-core-v2.0-os.html#metadata_module) maps fairly easily to JLIFF.  The module makes use of the `<mda:metadata>` element, which can be present within a `<file>`, `<group>`, or `<unit>`.  `metadata` contains `meta` key/value pairs organized in to a potentially nested `metaGroup` structure:

```
(from section 5.4.4.1):

Legend:

+ = one or more

<metadata>
|
+---<metaGroup> +
  |
  +---At least one of (<metaGroup> OR <meta>)
      |
      +---<meta>
```

A mapping to JSON might look like this:
* `metadata` - a property on a `file`, `group`, or `unit` object.  Its value is an array of implicit `metaGroup` objects.
* `metaGroup` - contains a value with the key `category` and an array with the key `meta`.
* `meta` - An array of key/value pairs, corresponding to individual `<meta>` elements in XLIFF, as well as objects representing nested `metaGroups`.

For example, here is a sample metadata representation in XLIFF 2.0 form:

```
<mda:metadata>
    <mda:metaGroup category="document_xml_attribute">
        <mda:meta type="version">3</mda:meta>
        <mda:meta type="phase">draft</mda:meta>
        <mda:metaGroup category="subgroup">
            <mda:meta type="breakfast">eggs</mda:meta>
        </mda:metaGroup>
    </mda:metaGroup>
</mda:metadata>
```
This sample contains a single group containing 2 properties, as well as a nested subgroup that contains an additional property.

An equivalent JLIFF representation might be:
```
"metadata" : [
    {
        "category" : "document_xml_attribute",
        "meta": [
            { "version" : "3" },
            { "phase": "draft" },
            {
                "category": "subgroup",
                "meta": [
                    { "breakfast" : "eggs" }
                ]
            }
        ]
    }
]
```
This can be modeled by the schema:
```
"metaData": {
  "type": "array",
  "items": { "$ref": "#/definitions/metaGroup" }
},
"metaGroup": {
  "type": "object",
  "properties": {
    "id": { "type": "string" },
    "appliesTo": { "type": "string", "enum": [ "source", "target", "ignorable" ] },
    "category": { "type": "string" },
    "meta": { 
      "type": "array",
      "items": {
        "oneOf": [
          {
            "type": "object",
            "patternProperties": { "^.*$": { "type": "string" } },
            "additionalProperties": false
          },
          { "$ref": "#/definitions/metaGroup" }
        ]
      }
    }
  },
  "additionalProperties": false,
  "required": [ "meta" ]
},
```
**Issues:**
* This does not address the question of namespaces, which do not have an easy equivalent in JSON.  It folds the `mda` namespace directly into the "root" JLIFF namespace.
* The data model is not precisely equivalent.  XLIFF 2.0 metadata allows for multiple values for a single `type` value, although the semantics of this are unclear.  In the JLIFF example, only a single value would be allowed, as `type` is handled as a property key.
* The `metaData` array does not permit an `id`.  XLIFF 2.0 metadata allows for an `id`.