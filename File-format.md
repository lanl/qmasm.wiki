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
