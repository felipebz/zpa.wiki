To generate meaningful results, this plugin must be able to parse correctly your code. Unfortunately, SQL syntax is very complex and has thousands of variations and since most of the coding rules target common SQL commands, it's not viable to implement the full SQL syntax.

Starting from the version 2.1, this plugin has an error recovery mechanism. This allows the parser to ignore invalid or unrecognized syntax and still report coding rules violation on the other commands of the file.

This feature is enabled by default, but it can be disabled using the property `sonar.plsql.errorRecoveryEnabled=false`.

**Example:**
```sql
declare
  x varchar2(10);
begin
  x := 'foo' -- missing semicolon
end;

declare
  x varchar2(10);
begin
  x := 'bar';
end;
```

If error recovery is disabled, the parser will raise the following error on line 5 and won't report any coding rule violation on the file:

```
com.sonar.sslr.api.RecognitionException: Parse error at line 5 column 0:

    1: declare
    2:   x varchar2(10);
    3: begin
    4:   x := 'foo'
  -->  end;
    6: 
    7: declare
    8:   x varchar2(10);
    9: begin
   10:   x := 'bar';
   11: end;
   12: EOF
```

When error recovery is enabled, the parser will ignore the first anonymous block (lines 1-5) and will parse correctly the second block.