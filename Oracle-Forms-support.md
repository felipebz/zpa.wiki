In Oracle Forms, many builtins need a reference to an object (blocks, items, alerts...). Unfortunately, the only way to pass a reference to an object is using a VARCHAR2 variable and these references are not checked by the compiler. 

There is a special rule in this plugin targeting thse Oracle Forms builtins: `Invalid reference to Oracle Forms object (plsql:InvalidReferenceToObject)`.