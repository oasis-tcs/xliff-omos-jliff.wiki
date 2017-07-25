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
- JLIFF schema 0.9.3 restructures `subunit` to model constraints on `segment` versus `ignorable` subunits.
- JLIFF schema 0.9.4 restructures the JLIFF object by providing a choice of `files`, `fragment`, `groups`, `units`. and `subunits` property with associated structures, adds `jliff` versioning and `srcLang`, `trgLang`, `srcDir`, and `trgDir` properties.
- Compatible to [XLIFF 2.0](https://docs.oasis-open.org/xliff/xliff-core/v2.0/os/xliff-core-v2.0-os.html).