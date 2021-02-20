Name
----

`qmasm`—Assemble a symbolic Hamiltonian into a numeric one

Synopsis
--------

`qmasm` [`-h`] [`-v`] [`--run`] [`-o` *file*] [`-O` [*level*]] [`--pin`=*pin*] [`--format`={`qubist`,`ocean`,`qbsolv`,`qmasm`,`minizinc`,`bqpjson`, `numpy`}] [`--values`={`bools`,`ints`}] [`--profile`=*name*] [`--solver`=*name*] [`--chain-strength`=*neg_num*] [`--pin-weight`=*neg_num*] [`--qubo`] [`--samples`=*pos_int*] [`--anneal-time`=*pos_int*] [`--spin-revs`=*pos_int*] [`--topology-file`=*file*] [`--postproc`={`none`,`sample`,`opt`}] [`--show`={`valid`,`all`,`best`}] [`--always-embed`] [`--composites`=*comp1*,*comp2*,…] [`--pack-qubits`=*pos_int*] [`--equality`=*float*] [`--physical`] [`--schedule`=(*T*,*S*),…] [`--visualize`] [*input* [*input* …]]

Options
-------

### Positional arguments

<dl>
  <dt>input</dt>
  <dd>file(s) from which to read a symbolic Hamiltonian</dd>
</dl>

### Optional arguments

<dl>
  <dt>-h, --help</dt>
  <dd>show this help message and exit</dd>

  <dt>-v, --verbose</dt>
  <dd>increase output verbosity (can be specified repeatedly)</dd>

  <dt>--run</dt>
  <dd>run the program on the current solver</dd>

  <dt>-o FILE, --output=<i>file</i></dt>
  <dd>file to which to write weights and strengths (default: none)</dd>

  <dt>-O [<i>level</i>]</dt>
  <dd>optimize the layout; at -O1, remove unnecessary qubits</dd>

  <dt>--pin PIN</dt>
  <dd>pin a set of qubits to a set of true or false values</dd>

  <dt>--format={qubist,ocean,qbsolv,qmasm,minizinc,bqpjson,numpy}</dt>
  <dd>output-file format</dd>

  <dt>--values={bools,ints}</dt>
  <dd>output solution values as Booleans or integers (default: bools)</dd>

  <dt>--profile=<i>name</i></dt>
  <dd>Profile name from dwave.conf to use</dd>

  <dt>--solver=<i>name</i></dt>
  <dd>Solver name from dwave.conf to use or one of the special names "exact", "sim-anneal", "tabu", "greedy", "kerberos[,<i>solver</i>]", or "qbsolv[,<i>solver</i>]"</dd>

  <dt>--chain-strength=<i>neg_num</i></dt>
  <dd>negative-valued chain strength (default: automatic)</dd>

  <dt>--pin-weight=<i>neg_num</i></dt>
  <dd>negative-valued pin weight (default: automatic)</dd>

  <dt>--qubo</dt>
  <dd>where supported, produce output files in QUBO rather than Ising format</dd>

  <dt>--samples=<i>pos_int</i></dt>
  <dd>number of samples to take (default: 1000)</dd>

  <dt>--anneal-time=<i>pos_int</i></dt>
  <dd>annealing time in microseconds (default: automatic)</dd>

  <dt>--spin-revs=<i>pos_int</i></dt>
  <dd>number of spin-reversal transforms to perform (default: 0)</dd>

  <dt>--topology-file=<i>file</i></dt>
  <dd>name of a file describing the topology (list of vertex pairs)</dd>

  <dt>--postproc={none,sample,opt}</dt>
  <dd>type of postprocessing to perform (default: "none")</dd>

  <dt>--show={valid,all,best}</dt>
  <dd>show valid solutions, all solutions, or the best (even if invalid) solutions (default: "valid")</dd>

  <dt>--always-embed</dt>
  <dd>when writing an output file, embed the problem in the physical topology even when not required (default: false)</dd>

  <dt>--composites=<i>comp1<i>,<i>comp2</i>,…</dt>
  <dd>wrap the solver within one or more composites (currently only "virtualgraph")</dd>

  <dt>--pack-qubits=<i>pos_int</i></dt>
  <dd>attempt to pack the problem into an <i>N</i>-qubit <q>corner</q> of the physical topology during embedding</dd>

  <dt>--equality=<i>float</i></dt>
  <dd>specify the maximum distance between energy levels to be considered equal</dd>

  <dt>--physical</dt>
  <dd>map variables containing a number to the physical qubits represented by that number</dd>

  <dt>--schedule=(<i>T</i>, <i>S</i>),…</dt>
  <dd>specify an annealing schedule as alternating lists of times (microseconds) and annealing fractions (0.0 to 1.0)</dt>

  <dt>--visualize</dt>
  <dd>run the <a href="https://docs.ocean.dwavesys.com/projects/inspector/">D-Wave Problem Inspector</a> on the result of the first submitted problem</dd>
</dl>

Description
-----------

QMASM fills a gap in the software ecosystem for [D-Wave's adiabatic quantum computers](http://www.dwavesys.com/) by shielding the programmer from having to know system-specific hardware details while still enabling programs to be expressed at a fairly low level of abstraction.  It is therefore analogous to a conventional macro assembler and can be used in much the same way: as a target either for programmers who want a great deal of control over the hardware or for compilers that implement higher-level languages.

A programmer expresses a [Hamiltonian function](https://en.wikipedia.org/wiki/Ising_model#Definition) not in terms of its *h* and *J* parameters but rather as a symbolic list of weights assigned to variables (instead of the *h*s) and strengths assigned to pairs of variables (instead of the *J*s).  Macros are available to facilitate code reuse.  `qmasm` can run the resulting Hamiltonian on a D-Wave system or simulator or save it to a file in a variety of formats.

Environment variables
---------------------

* `QMASMCACHE`

  Directory in which to cache program embeddings to speed up subsequent executions of identically structured programs

* `QMASMPATH`

  List of colon-separated directories in which to search for QMASM libraries loaded with the `!include` directive

Notes
-----

The `--pin` option takes the same sort of `:=` arguments described in the [file-format documentation](File-format), for example `--pin="good := TRUE"`.  The `--pin` option can be specified repeatedly, and each use can include multiple assignments, as in `--pin="A B C D E := 1 1 0 0 1"`.

`-O` is synonymous with `-O1`.

The `--format` option can save a QUBO or Ising problem in any of the following formats:

* `ocean`.  Save as a Python program that calls [D-Wave's Ocean API](https://docs.ocean.dwavesys.com/).

* `qbsolv`.  Save in [qbsolv `.qubo` format](https://docs.ocean.dwavesys.com/projects/qbsolv/en/latest/source/format.html).

* `minizinc`.  Save in [MiniZinc `.mzn` format](https://www.minizinc.org/doc-latest/index.html).

* `bqpjson`.  Save in [bqpjson `.bqpjson` format](https://bqpjson.readthedocs.io/en/latest/bqpjson_format.html).

* `numpy`.  Save in [NumPy compressed `.npz` format](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html).

* `qubist`.  Save in Qubist `.qb` format.  Largely deprecated.

With `--format=qbsolv`, `--format=minizinc`, `--format=bqpjson`, and `--format=numpy`, QMASM normally writes hardware-independent output.  The `--always-embed` option tells QMASM instead to output the problem as embedded for the current hardware.

One can estimate how large a system would be needed to embed a problem by defining larger topologies with `--topology-file`.  The `qmasm-gen-*` scripts in QMASM's [`extras` directory](https://github.com/lanl/qmasm/tree/master/extras) can help produce topology files.

With the `--physical` option, variables containing numbers are mapped to those physical qubits when run on a structured solver (e.g., D-Wave hardware).  For example, variable `60minutes` would be mapped to physical qubit 60.  The number can appear anywhere in the variable name, so `car[54]` would be mapped to physical qubit 54.  If multiple numbers appear, the variable is mapped to all of them.  Hence, `9_to_5` will be mapped to both qubits 9 and 5, with the two chained together.  `qmasm` will report an error if any qubits or couplers used do not exist in the physical topology.  `qmasm` allows both explicitly and automatically mapped variables in the same program. `--physical` applies only to variables whose name contains a number; all other variables are embedded automatically.

When using the hybrid solvers `--solver=kerberos` or `--solver=qbsolv`, an underlying solver can be specified by appending a comma and the solver's name, as in `--solver=kerberos,DW_2000Q_6` or `--solver=qbsolv,neal`.  If not specified, `qmasm` will select an underlying solver itself.

The [Kerberos hybrid sampler](https://docs.ocean.dwavesys.com/projects/hybrid/en/latest/reference/reference.html#module-hybrid.reference.kerberos) (`--solver=kerberos`) can consume quite a bit of time (say, tens of seconds) per sample.  Consider reducing the number of samples (`--samples`) from its default of 1000 to a much smaller number.

The parser for `--schedule` is currently quite forgiving.  It accepts any even-length sequence of floating-point numbers with arbitrary delimiters.
