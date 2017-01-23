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
- Address the question of modularity and how XLIFF modules and extensibility work in JLIFF (see [[Extensibility-and-Modularity]])
