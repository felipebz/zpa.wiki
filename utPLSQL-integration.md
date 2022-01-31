[utPLSQL](https://github.com/utPLSQL/utPLSQL) is a unit testing framework for Oracle PL/SQL and this guide will help you to upload the test results and coverage report to the SonarQube dashboard. Basic knowledge of [SonarScanner](https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/) and [utPLSQL-cli](https://github.com/utPLSQL/utPLSQL-cli) is expected.

This guide is compatible only with the current version of utPLSQL, also known as "utPLSQL v3". utPLSQL v2 isn't supported and it doesn't have any option mentioned below.

# General recommendations

PL/SQL, differently from some languages, doesn't have a standard directory layout for project files. Here are some tips that can be useful on how to organize the source files and setup the code analysis:

* **Keep the "main" and the "test" sources in separate directory trees.** For example, use `src` for main sources and `test` for test sources, instead of `src` and `src/test`.
* **Name the files consistently to allow the mapping of each program unit on the database to a project file easily.** For example, for a procedure called `my_proc` and a function called `my_func`, the files could be named as `my_proc.prc` and `my_func.fnc`, respectively.
* **Store each program unit on a separate file.** Don't put multiple units on the same file. Package specification and body also needs to be stored on inidividual files, otherwise the coverage data won't match the file.
* **Compile the files using `PLSQL_OPTIMIZE_LEVEL` defined as `0` or `1`, so the coverage data will match the source code correctly.** In higher optimization levels the Oracle compiler applies many modern optimization techniques including changes which may move source code relatively far from its original location.

# Analyzing test files

To analyze the test sources, set the analysis parameter `sonar.tests` to the directories containing test source files.

ZPA, unlike SonarPLSQL, also has first-class support to test files with complete code and symbol highlighting, code analysis and has [a few coding rules targeting utPLSQL](https://sonarqube.felipezorzo.com.br/coding_rules?languages=plsqlopen&tags=utplsql). Check our [demo instance](https://sonarqube.felipezorzo.com.br/code?id=utPLSQL&selected=utPLSQL%3Atest).

# Generating test and coverage reports

utPLSQL provides two reports that produce reports consumable by SonarQube: `ut_sonar_test_reporter` for test data and `ut_coverage_sonar_reporter` for coverage data.

SonarQube perform analysis based on source code in project files, but utPLSQL executes the unit tests from the source compiled on the database and it doesn't have any knowledge about the project files. 

Therefore, to generate the test and coverage reports as required by SonarQube (containing the paths of each file), utPLSQL provides a functionality for mapping database object names to project files.

The SonarQube reporters will only provide valid reports when the options `-source_path` and `-test_path` are provided and utPLSQL-cli is executed from the project's root path.

By default, utPLSQL will convert the database objects into file paths using the following pattern:

```/[object_owner.]object_name.object_type```

The `object_owner` in the filename is optional.

Also by default, utPLSQL will identify the object type by its file extension. The table below represents the default mapping of file extensions to object types.

| file extension | object type |
| -------------- | ----------- |
| tpb | type body |
| pkb | package body |
| bdy | package body |
| trg | trigger |
| fnc | function |
| prc | procedure |

## Basic example

This is an example of project layout that follows the default configuration of utPLSQL:

```
├── src
│   ├── award_bonus.prc
│   └── betwnstr.fnc
└── test
    ├── test_award_bonus.pkb
    ├── test_award_bonus.pks
    ├── test_betwnstr.pkb
    └── test_betwnstr.pks
```

And the same example with the explicit schema, which is also recognized by default:

```
├── src
│   ├── scott.award_bonus.prc
│   └── scott.betwnstr.fnc
└── test
    ├── scott.test_award_bonus.pkb
    ├── scott.test_award_bonus.pks
    ├── scott.test_betwnstr.pkb
    └── scott.test_betwnstr.pks
```

To generate the test and coverage reports of this project, from the project's root path, we could use this command:

```utplsql run scott/tiger@localhost:1521/orcl -f=ut_sonar_test_reporter -o=tests.xml -f=ut_coverage_sonar_reporter -o=coverage.xml -source_path=src -test_path=test```

Where:

* `utplsql`: the utPLSQL-cli executable
* `run`: the command to execute the unit tests
* `scott/tiger@localhost:1521/orcl`: the database connection URL
* `-f=ut_sonar_test_reporter -o=tests.xml`: enables the test reporter and export its result to a file named `tests.xml`
* `-f=ut_coverage_sonar_reporter -o=coverage.xml`: enables the coverage reporter and export its result to a file named `coverage.xml`
* `-source_path=src`: location of the main sources
* `-test_path=test`: location of the test sources

As result, two files will be generated: `tests.xml` and `coverage.xml`.

Then, set the analysis parameters `sonar.testExecutionReportPaths=tests.xml` and `sonar.coverageReportPaths=coverage.xml` to import these files to SonarQube.

## Example with different file extensions

This example uses the extension `.fun` for functions and `.pcd` for procedures:

```
├── src
│   ├── award_bonus.pcd
│   └── betwnstr.fun
└── test
    ├── test_award_bonus.pkb
    ├── test_award_bonus.pks
    ├── test_betwnstr.pkb
    └── test_betwnstr.pks
```

In this scenario the parameter `-type_mapping` can be used to override the default mapping:

```-type_mapping="fun=FUNCTION/pcd=PROCEDURE/pkb=PACKAGE BODY"```

The `type_mapping` should be combined with `source_path` and `test_path` accordingly. The complete command line for this example is:

```
utplsql \
  run scott/tiger@localhost:1521/orcl \
  -f=ut_sonar_test_reporter -o=tests.xml \
  -f=ut_coverage_sonar_reporter -o=coverage.xml \
  -source_path=src \
  -type_mapping="fun=FUNCTION/pcd=PROCEDURE/pkb=PACKAGE BODY" \
  -test_path=test \
  -type_mapping="fun=FUNCTION/pcd=PROCEDURE/pkb=PACKAGE BODY"
```

By doing this the `type_mapping` will be applied to both main and test sources.

## Example with dedicated folders for each file type

In the project below all files have the extension `.sql` and they're separated in directories by their file type, using the naming convention `/object_type/object_owner.object_name.sql`

```
├── src
│   ├── functions
│   |   └── scott.betwnstr.sql
│   └── procedures
│       └── scott.award_bonus.sql
└── test
    ├── package_bodies
    |    ├── scott.test_award_bonus.sql
    |    └── scott.test_betwnstr.sql
    └── package_specifications
        ├── scott.test_award_bonus.sql
        └── scott.test_betwnstr.sql
```

The naming convention can be represented by the following regular expression:

```
/(\w+)/(\w+)\.(\w+)\.sql$
 ──┬── ──┬──  ──┬──
   |     |      └── third group: object name
   |     └─ second group: object owner
   └─ first group: object type
```

This can be "translated" to the following parameters:

* `-regex_expression="/(\w+)/(\w+)\.(\w+)\.sql$"`: defines the naming convention
* `-owner_subexpression=2`: which group corresponds to the object owner
* `-name_subexpression=3`: which group corresponds to the object name
* `-type_subexpression=1`: which group corresponds to the object type
* `-type_mapping="packages_bodies=PACKAGE BODY/procedures=PROCEDURE/functions=FUNCTION"`: maps the directory names to the corresponding object type

The complete command line for this example is:

```
utplsql \
  run scott/tiger@localhost:1521/orcl \
  -f=ut_sonar_test_reporter -o=tests.xml \
  -f=ut_coverage_sonar_reporter -o=coverage.xml \
  -source_path=src \
  -regex_expression="/(\w+)/(\w+)\.(\w+)\.sql$" \
  -owner_subexpression=2 \
  -name_subexpression=3 \
  -type_subexpression=1 \
  -type_mapping="packages_bodies=PACKAGE BODY/procedures=PROCEDURE/functions=FUNCTION \
  -test_path=test \
  -regex_expression="/(\w+)/(\w+)\.(\w+)\.sql$" \
  -owner_subexpression=2 \
  -name_subexpression=3 \
  -type_subexpression=1 \
  -type_mapping="packages_bodies=PACKAGE BODY/procedures=PROCEDURE/functions=FUNCTION
```

## Advanced cases

If the project structure doesn't correspond to any example on this page, you can check the [utPLSQL documentation on this topic](http://utplsql.org/utPLSQL/develop/userguide/coverage.html) to read more details on how to map the files.
