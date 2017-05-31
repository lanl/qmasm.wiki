Name
----

`qmasm-ground-state`—Compute the ground state of a QMASM macro

Synopsis
--------

`qmasm-ground-state` [`-h`] [`-m` *macro*] [`-v`] [*input* [*input* …]]

Options
-------

### Positional arguments

<dl>
  <dt>input</dt>
  <dd>file from which to read a symbolic Hamiltonian</dd>
</dl>

### Optional arguments

<dl>
  <dt>-h, --help</dt>
  <dd>show this help message and exit</dd>

  <dt>-v, --verbose</dt>
  <dd>increase output verbosity (can be specified repeatedly)</dd>

  <dt>-a, --all</dt>
  <dd>output all states, not just the ground state</dd>

  <dt>-p <i>precision</i>, --precision=<i>precision</i></dt>
  <dd>minimum difference between two floating-point values to be considered different</dd>

  <dt>-m <i>macro</i>, --macro=<i>macro</i></dt>
  <dd>name of a macro whose ground state should be reported</dd>
</dl>

Description
-----------

`qmasm-ground-state` can help debug a QMASM program by extracting a macro and outputting its complete ground state.  `qmasm-ground-state` is not at all sophisticated; it exhaustively considers all possible values for each variable and reports the combinations the result in the lowest energy.  Consequently, `qmasm-ground-state` should not be pointed to large (many-variable) macros because it will take an excessively long time to run.

Examples
--------

The [`sort4.qmasm`](https://github.com/lanl/qmasm/blob/master/examples/sort4.qmasm) example program relies on a comparator defined in [`comparator.qmasm`](https://github.com/lanl/qmasm/blob/master/examples/comparator.qmasm).  `comparator.qmasm` defines a `comparator` macro that is supposed to sort two bits, `$a` and `$b` into `$min` and `$max`.  That is, `$max` should be set to the maximum of the two bits, and `$min` should be set to their minimum.  The following is how `qmasm-ground-state` can be used to verify that behavior:
```
$ qmasm-ground-state --macro=comparator sort4.qmasm
=== MACRO: comparator ===

  $a   $b $max $min     Energy GS
---- ---- ---- ---- ---------- --
  -1   -1   -1   -1      -2.50  Y
  -1   +1   +1   -1      -2.50  Y
  +1   -1   +1   -1      -2.50  Y
  +1   +1   +1   +1      -2.50  Y

=== GAP: 1.0 ===
```

As can be seen in the above, `comparator` indeed looks correct.  The ground state is four-fold degenerate and includes exactly the four possibilities for `$a` and `$b` plus their associated `$max` and `$min` values.  The ground state has an energy of -2.50, and there is a gap of 1.0 from the ground state to the first excited state (i.e., the first excited state has energy -1.50).

The `GS` (ground state) column indicates that all four rows represent ground-state energy.  This column is meaningful only when `--verbose` is specified, as this causes *all* rows to be output, not just the ground-state rows:
```
$ qmasm-ground-state --verbose --macro=comparator sort4.qmasm
=== MACRO: comparator ===

  $a   $b $max $min     Energy GS
---- ---- ---- ---- ---------- --
  -1   -1   -1   -1      -2.50  Y
  -1   -1   -1   +1       4.50  N
  -1   -1   +1   -1      -1.50  N
  -1   -1   +1   +1       3.50  N
  -1   +1   -1   -1      -1.50  N
  -1   +1   -1   +1       1.50  N
  -1   +1   +1   -1      -2.50  Y
  -1   +1   +1   +1      -1.50  N
  +1   -1   -1   -1      -1.50  N
  +1   -1   -1   +1       1.50  N
  +1   -1   +1   -1      -2.50  Y
  +1   -1   +1   +1      -1.50  N
  +1   +1   -1   -1       3.50  N
  +1   +1   -1   +1       2.50  N
  +1   +1   +1   -1       0.50  N
  +1   +1   +1   +1      -2.50  Y

=== GAP: 1.0 ===
```
In the above, the `GS` column distinguishes the rows that compose the ground state (`Y` for "yes") and those that represent an excited state (`N` for "no").
