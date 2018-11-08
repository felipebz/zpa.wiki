The easiest way to extend the SonarQube PL/SQL Community plugin with custom coding rules is to grab the template project from there and import in your favorite IDE: https://github.com/felipebz/sonar-plsql/tree/master/plsql-custom-rules

# Customizing the pom.xml

Before diving into code, you probably want to customize some properties in the [pom.xml file](https://github.com/felipebz/sonar-plsql/blob/master/plsql-custom-rules/pom.xml).

Properties such as `groupId`, `artifactId`, `version`, `name` and `description` can be freely modified.

The `sonar-plugin-api` dependency represents the minimum version of SonarQube your plugin will support. You also need a dependency on the `sonar-plsql-open-plugin` and, optionally, a dependency on `plsql-checks-testkit` for easier testing.

It is important to note that the `sonar-packaging-maven-plugin` is required and it contains the entry point of the plugin, as provided in the property `pluginClass`. If you refactor the code or rename the class extending org.sonar.api.SonarPlugin, you will have to change this configuration.

# Creating the repository

SonarQube groups the rules in repositories, so we need to declare a repository first. You can just change the repository key and name in the [PlSqlCustomRulesDefinition class](https://github.com/felipebz/sonar-plsql/blob/master/plsql-custom-rules/src/main/java/com/company/plsql/PlSqlCustomRulesDefinition.java).

# Writing a check

To create a check, you can create a subclass of `org.sonar.plsqlopen.checks.AbstractBaseCheck`. You can use the `org.sonar.check.Rule` and `org.sonar.squidbridge.annotations.SqaleConstantRemediation` annotations to configure the check metadata (name, description, key...).

Very often you'll need to override just two methods:
* `init()`: subscribe to the desired grammar rules
* `visitNode(AstNode)`: analyze the nodes that match the subscribed grammar rules

Suppose you want to write a rule that check for DMLs targeting the USER table. First of all, we need to check the AST to plan how to write the check. The AST can be verified with the sslr-plsql-toolkit project:

![](https://raw.githubusercontent.com/wiki/felipebz/sonar-plsql/img/sslr-toolkit.png)

Let's start subscribing the DML_TABLE_EXPRESSION_CLAUSE rule:

```java
public void init() {
    subscribeTo(DmlGrammar.DML_TABLE_EXPRESSION_CLAUSE);
}
```

So, every instance of the DML_TABLE_EXPRESSION_CLAUSE rule will trigger the visitNode method. Then we can check if it is a TABLE_REFERENCE to the table named USERS andd create a violation indicating the table usage:

(plugin version < 2.3.0)
```java
public void visitNode(AstNode node) {
    AstNode table = node.getFirstChild(DmlGrammar.TABLE_REFERENCE);

    if (table != null && table.getTokenOriginalValue().equalsIgnoreCase("user")) {
        getPlSqlContext().createViolation(this, "Replace this query by a function of the USER_WRAPPER package.", table);
    }
}
```

Or:

(plugin version >= 2.3.0)
```java
public void visitNode(AstNode node) {
    AstNode table = node.getFirstChild(DmlGrammar.TABLE_REFERENCE);

    if (table != null && table.getTokenOriginalValue().equalsIgnoreCase("user")) {
        addIssue(table, "Replace this query by a function of the USER_WRAPPER package.");
    }
}
```

After create the rule, you need to add it to the [check list](https://github.com/felipebz/sonar-plsql/blob/master/plsql-custom-rules/src/main/java/com/company/plsql/PlSqlCustomRulesPlugin.java#L24).

# Testing the check

To test your check, you only need two files. A class to execute the tests:

```java
public class ForbiddenDmlCheckTest {

    @Test
    public void test() {
        PlSqlCheckVerifier.verify("src/test/resources/forbidden-dml.sql", new ForbiddenDmlCheck());
    }
    
}
```

And the corresponding sql file:

```sql
select * 
  from user u; -- Noncompliant {{Replace this query by a function of the USER_WRAPPER package.}}
--     ^^^^
```

The `-- Noncompliant` comment is required to indicate that you are expecting a issue in this line. The double braces contains the message that you expects to see in the SonarQube UI.

Optionally, you can indicate the precise location of the issue using carets (like this example, with carets pointing to the "user" word).

# Deploy the plugin

Just build the plugin with a standard maven command (`mvn package`) and copy the .jar file created in the target directory to the SonarQube server ($SONARQUBE_HOME/extensions/plugins).