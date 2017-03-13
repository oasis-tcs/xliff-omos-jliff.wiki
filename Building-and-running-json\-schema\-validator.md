As schema and example sizes increase, using an online JSON validator is increasingly cumbersome.

One alternative is to use the [json-schema-validator](https://github.com/daveclayton/json-schema-validator) project, which can be built and run locally.  Unfortunately, the validator doesn't have downloadable binaries, so you will need to build it yourself.

This writeup is heavily geared towards using the command-line, but these tasks are also possible in Eclipse or another IDE.

## Building the validator

You will need git and JDK 1.6 or later.

* `git clone https://github.com/daveclayton/json-schema-validator.git`
* `cd json-schema-valiator`
* `./gradlew build`  # If you don't have gradle installed, you may need to run this twice 

When the build completes, the validator should be in `build/libs/json-schema-validator-2.2.6.jar`.  You can move this JAR elsewhere, or run it from its build location.

## Running the validator

The JAR is runnable and takes a schema file and one or more JSON files as arguments.  I use a shell script wrapper to point to the location of the tool:

    #!/bin/bash
    VALIDATOR_BUILD=$HOME/src/json-schema-validator/build/libs
    java -jar $VALIDATOR_BUILD/json-schema-validator-2.2.6-lib.jar "$@"

Then I can run the shell script like this:

    # Validate one file
    ./validate.sh jliff-schema-0.9.3.json jliff-example1-0.9.3.json
    # Validate multiple files
    ./validate.sh jliff-schema-0.9.3.json jliff-example1-0.9.3.json jliff-example2-0.9.3.json jliff-example3-0.9.3.json

