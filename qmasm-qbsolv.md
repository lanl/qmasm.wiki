Name
----

`qmasm-qbsolv`—QMASM-specific wrapper script for `qbsolv`

Synopsis
--------

`qmasm-qbsolv` [*`qbsolv` options*]

Options
-------

`qmasm-qbsolv` takes exactly the same arguments as [`qbsolv`](https://github.com/dwavesystems/qbsolv).  See [the `qbsolv` documentation](https://github.com/dwavesystems/qbsolv/blob/master/doc/qbsolv.pdf) for descriptions of the command-line options.

Description
-----------

When QMASM is instructed via `--format=qbsolv` to output a `.qubo` file, it includes some special header comments that record the association between program variables and `qbsolv` solution bits.  `qmasm-qbsolv` is a small script that runs `qbsolv` on a QMASM-generated `.qubo` file then postprocesses the output to report it in terms of the original QMASM program.

Example
-------

Consider the [QMASM circuit-satisfiability program](https://github.com/lanl/qmasm/tree/master/examples#circuit-satisfiability) from the [QMASM examples directory](https://github.com/lanl/qmasm/tree/master/examples).  One can convert this to `.qubo` format as follows:
```bash
qmasm --format=qbsolv -o circsat.qubo --pin="x10 := true" circsat.qmasm
```
When ordinary `qbsolv` executes `circsat.qubo`, its output can be hard to interpret:
```
$ qbsolv -i circsat.qmasm
34 Number of bits in solution
0101111111100111101101101111111010
-10.00020 Energy of solution
0 Number of Partitioned calls
 0.00949 seconds of classic cpu time
```
In contrast, `qmasm-qbsolv`'s output is expressed in terms of named program variables, making it far more readable:
```
$ qmasm-qbsolv -i circsat.qmasm
# 34 Number of bits in solution
# 0101111111100111101101101111111010
# -10.00020 Energy of solution
# 0 Number of Partitioned calls
#  0.00949 seconds of classic cpu time

Solution #1 (energy = -10.00, tally = 1):

    Name(s)  Spin  Boolean
    -------  ----  -------
    x1         +1  True
    x10        +1  True
    x2         +1  True
    x3         -1  False
```
