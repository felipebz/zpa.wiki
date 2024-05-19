[utPLSQL](https://github.com/utPLSQL/utPLSQL) is a unit testing framework for Oracle PL/SQL and this guide will help you to upload the test results and coverage report to the SonarQube dashboard. Basic knowledge of [SonarScanner](https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/) and [utPLSQL-cli](https://github.com/utPLSQL/utPLSQL-cli) is expected.

This guide is solely compatible with the current version of utPLSQL, known as "utPLSQL v3". The utPLSQL v2 is not supported and lacks the options mentioned below.

# General Recommendations

Unlike some languages, PL/SQL does not have a standard directory layout for project files. Here are some tips that may help in organizing the source files and setting up code analysis:

* **Separate the "main" and "test" sources into distinct directory trees.** For example, use `src` for main sources and `test` for test sources, rather than `src` and `src/test`.
* **Consistently name the files to facilitate easy mapping of each program unit in the database to a project file.** For example, name the files for a procedure called `my_proc` and a function called `my_func` as `my_proc.prc` and `my_func.fnc`, respectively.
* **Store each program unit in its own file.** Avoid placing multiple units in a single file. Package specifications and bodies should also be stored in separate files to ensure the coverage data corresponds with the file.
* **Compile the files with `PLSQL_OPTIMIZE_LEVEL` set to `0` or `1` to ensure the coverage data accurately matches the source code.** At higher optimization levels, the Oracle compiler implements various modern optimization techniques that can significantly alter the source code's original location.

# Analyzing test files

To analyze test sources, configure the `sonar.tests` analysis parameter to point to the directories that contain the test source files.

ZPA offers superior support for test files compared to SonarPLSQL, providing full code and symbol highlighting, code analysis, and includes [a few coding rules targeting utPLSQL](https://sonarqube.felipezorzo.com.br/coding_rules?languages=plsqlopen&tags=utplsql). For an example, refer to our [demo project](https://github.com/felipebz/utplSQL-demo-project).

> [!NOTE]
> Enhanced support for tests and coverage reports is set to arrive in ZPA 3.5.0, as outlined in issue [#156](https://github.com/felipebz/zpa/issues/156).

# Generating test and coverage reports

utPLSQL offers two types of reports that are compatible with SonarQube: `ut_sonar_test_reporter` for test execution data and `ut_coverage_sonar_reporter` for coverage data.

SonarQube analyzes the source code in project files, whereas utPLSQL runs unit tests from the source compiled in the database without knowledge of the project files.

To produce test and coverage reports that meet SonarQube's requirements (including the file paths), utPLSQL includes a feature to map database object names to project files.

The SonarQube reporters will generate valid reports only if the `-source_path` and `-test_path` options are used and the utPLSQL-cli is run from the root path of the project.

By default, utPLSQL converts database objects into file paths using the pattern:

```/[object_owner.]object_name.object_type```

Including the `object_owner` in the filename is optional.

Additionally, by default, utPLSQL determines the object type through its file extension. The table below shows the default mapping of file extensions to object types.

| file extension | object type |
| -------------- | ----------- |
| tpb | type body |
| pkb | package body |
| bdy | package body |
| trg | trigger |
| fnc | function |
| prc | procedure |

## Basic example

Here is a project layout example that adheres to the default configuration of utPLSQL.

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

The same example, when applied with an explicit schema, is also recognized by default.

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

To generate test and coverage reports for this project from the root path, the following command can be used:

```utplsql run scott/tiger@localhost:1521/orcl -f=ut_sonar_test_reporter -o=tests.xml -f=ut_coverage_sonar_reporter -o=coverage.xml -source_path=src -test_path=test```

Explanation:

* `utplsql`: the utPLSQL command-line interface
* `run`: the command to initiate unit tests
* `scott/tiger@localhost:1521/orcl`: the database connection string
* `-f=ut_sonar_test_reporter -o=tests.xml`: activates the test reporter and outputs the results to `tests.xml`
* `-f=ut_coverage_sonar_reporter -o=coverage.xml`: activates the coverage reporter and outputs the results to `coverage.xml`
* `-source_path=src`: specifies the location of the source code
* `-test_path=test`: specifies the location of the test code

As a result, two files will be generated: `tests.xml` and `coverage.xml`.

Next, configure the analysis parameters `sonar.testExecutionReportPaths=tests.xml` and `sonar.coverageReportPaths=coverage.xml` to import these files into SonarQube.

## Example with different file extensions

This example utilizes the `.fun` extension for functions and the `.pcd` extension for procedures:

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

In this scenario, the parameter `-type_mapping` can be used to override the default mapping:

```-type_mapping="fun=FUNCTION/pcd=PROCEDURE/pkb=PACKAGE BODY"```

`type_mapping` should be used in conjunction with `source_path` and `test_path` as needed. The complete command line for this example would be:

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

These arguments will result in the `type_mapping` being applied to both the main and test sources.

## Example with dedicated folders for each file type

In the project below, all files possess the `.sql` extension and are organized into directories based on their file type, adhering to the naming convention `/object_type/object_owner.object_name.sql`.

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

The naming convention is defined by the following regular expression:

```
/(\w+)/(\w+)\.(\w+)\.sql$
 ──┬── ──┬──  ──┬──
   |     |      └── third group: object name
   |     └─ second group: object owner
   └─ first group: object type
```

This can be interpreted as the following parameters:

* `-regex_expression="/(\w+)/(\w+)\.(\w+)\.sql$"`: specifies the naming convention
* `-owner_subexpression=2`: identifies the group corresponding to the object owner
* `-name_subexpression=3`: identifies the group corresponding to the object name
* `-type_subexpression=1`: identifies the group corresponding to the object type
* `-type_mapping="packages_bodies=PACKAGE BODY/procedures=PROCEDURE/functions=FUNCTION"`: associates the directory names with the respective object types

The complete command line for this example would be:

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

Should the project structure not match any examples provided here, you may refer to the [utPLSQL documentation on this subject](http://utplsql.org/utPLSQL/develop/userguide/coverage.html) for a more detailed guide on file mapping.
