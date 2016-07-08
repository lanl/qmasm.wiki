An input file (typical extension: `.qasm`) is parsed line-by-line.  Each line must be in one of the formats listed below.

Statements
----------

* <_symbol_> <_weight_>

  Assign a point weight to a given symbol.

* <_symbol1_> <_symbol2_> <_strength_>

  Assign a coupler strength between two symbols.

* <_symbol1_> `=` <_symbol2_>

  Create a chain (strong coupler) betwen two symbols.

* <_symbol1_> `<->` <_symbol2_>

  Indicate that two symbols are aliases of each other (i.e., two names for the same variable).

* <_symbol_> `:=` <_value_>

  Force a symbol to have a given Boolean value.

Directives
----------

* `!alias` <_symbol_> <_token_>

  Replace a symbol with a given textual token in subsequent appearances.

* `!begin_macro` <_macro-name_> … `!end_macro` <_macro-name_>

  Assign a name to a block of statements so it can easily be reused.

* `!include` <_filename_>

  Process a named auxiliary file as if its contents were pasted into the current file.  If the filename appears within double quotes (`"helper"`), QASM searches the current directory for the file.  If the filename appears within angle brackets (`<helper>`), QASM additionally searches all directories named by the `QASMPATH` environment variable.  If no file extension is specified, `.qasm` is assumed.

* `!use_macro` <_macro-name_> <_instance-name_>

  Instantiate a macro, prefixing each symbol it references with a given instance name followed by a period.  For example, if macro `mymacro` includes the line `XYZ 123`, `!use_macro mymacro ABC` performs the equivalent of `ABC.XYZ 123`.
