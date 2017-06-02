Name
----

`qmasm`—Assemble a symbolic Hamiltonian into a numeric one

Synopsis
--------

`qmasm` [`-h`] [`-v`] [`-r`] [`-o` *file*] [`-f` {`qubist`,`dw`,`qbsolv`,`qmasm`,`minizinc`,`bqpjson`}] [`-O` [*level*]] [`-p` *pin*] [`-d` {`yes`,`no`,`maybe`}] [`--values` {`bools`,`ints`}] [`-a`] [`-C` *neg_num*] [`-P` *neg_num*] [`-q`] [`-s` *pos_int*] [`--anneal-time`=*pos_int*] [`--spin-revs`=*pos_int*] [`--extra-args` *extra_args*] [`--topology-file` *file*] [`-E`] [`--postproc`={`""`,`sample`,`opt`}] [*input* [*input* …]]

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

  <dt>-r, --run</dt>
  <dd>run the generated quantum machine instruction (QMI)</dd>

  <dt>-o <i>file</i>, --output=<i>file</i></dt>
  <dd>file to which to write weights and strengths</dd>

  <dt>-f {qubist,dw,qbsolv,qmasm,minizinc,bqpjson}, --format={qubist,dw,qbsolv,qmasm,minizinc,bqpjson}</dt>
  <dd>output-file format</dd>

  <dt>-O [<i>level</i>]</dt>
  <dd>optimize the layout; at -O1, remove unnecessary qubits; at -O2 additionally pack into fewer unit cells</dd>

  <dt>-p <i>pin</i>, --pin=<i>pin</i></dt>
  <dd>pin a set of qubits to a set of true or false values</dd>

  <dt>-d {yes,no,maybe}, --discard={yes,no,maybe}</dt>
  <dd>always, never, or if otherwise no solutions, discard solutions with broken chains or broken pins</dd>

  <dt>--values {bools,ints}</dt>
  <dd>output solution values as Booleans or integers</dd>

  <dt>-a, --all-solns</dt>
  <dd>output all solutions, not just those at the minimal energy level (implied by `-v -v`)</dd>

  <dt>-C <i>neg_num</i>, --chain-strength <i>neg_num</i></dt>
  <dd>negative-valued chain strength (default: automatic)</dd>

  <dt>-P <i>neg_num</i>, --pin-strength <i>neg_num</i></dt>
  <dd>negative-valued pin strength (default: automatic)</dd>

  <dt>-q, --qubo</dt>
  <dd>treat inputs as QUBOs rather than Ising systems</dd>

  <dt>-s <i>pos_int</i>, --samples <i>pos_int</i></dt>
  <dd>number of samples to take (default: 1000)</dd>

  <dt>--anneal-time=<i>pos_int</i></dt>
  <dd>annealing time in microseconds (default: 20)</dd>

  <dt>--spin-revs=<i>pos_int</i></dt>
  <dd>number of spin-reversal transforms to perform (default: 0)</dd>

  <dt>--extra-args=<i>extra_args</i></dt>
  <dd>extra arguments to pass to a solver command</dt>

  <dt>--topology-file=<i>file</i></dt>
  <dd>name of a file describing the topology (list of vertex pairs)</dd>

  <dt>-E, --always-embed</dt>
  <dd>embed the problem in the physical topology even when not required</dd>

  <dt>--postproc={"",sample,opt}</dt>
  <dd>type of postprocessing to perform (default: none)</dd>
</dl>

Description
-----------

QMASM fills a gap in the software ecosystem for [D-Wave's adiabatic quantum computers](http://www.dwavesys.com/) by shielding the programmer from having to know system-specific hardware details while still enabling programs to be expressed at a fairly low level of abstraction.  It is therefore analogous to a conventional macro assembler and can be used in much the same way: as a target either for programmers who want a great deal of control over the hardware or for compilers that implement higher-level languages.

A programmer expresses a [Hamiltonian function](https://en.wikipedia.org/wiki/Ising_model#Definition) not in terms of its *h* and *J* parameters but rather as a symbolic list of weights assigned to variables (instead of the *h*s) and strengths assigned to pairs of variables (instead of the *J*s).  Macros are available to facilitate code reuse.  `qmasm` can run the resulting Hamiltonian on a D-Wave system or simulator or save it to a file in a variety of formats.

Environment variables
---------------------

None of the following environment variables are mandatory to set, but all can be used to control QMASM's behavior.

Environment variables beginning with `DW_INTERNAL__` are set implicitly by D-Wave's `dw` tool (part of their qOp package) and honored by QMASM:

* `DW_INTERNAL__HTTPLINK`

  URL for connecting to a remote D-Wave system

* `DW_INTERNAL__HTTPPROXY`

  URL of a proxy server for connecting to a remote D-Wave system

* `DW_INTERNAL__SOLVER`

  Local or remote solver to use to minimize the objective function

* `DW_INTERNAL__TOKEN`

  Token that uniquely identifies a user to a remote D-Wave system

The following environment variables are unique to QMASM:

* `QMASMCACHE`

  Directory in which to cache program embeddings to speed up subsequent executions of identically structured programs

* `QMASMPATH`

  List of colon-separated directories in which to search for QMASM libraries loaded with the `!include` directive

Notes
-----

The `--pin` option takes the same sort of `:=` arguments described in the [file-format documentation](File-format), for example `--pin="good := TRUE"`.  The `--pin` option can be specified repeatedly, and each use can include multiple assignments, as in `--pin="A B C D E := 1 1 0 0 1"`.

`-O` is synonymous with `-O1`.  The `-O2` option causes QMASM to compile the program substantially slower than normal because it repeatedly attempts to pack the qubits into as few unit cells as possible.

With `--format=qbsolv`, QMASM normally outputs a QUBO in `qbsolv` format *before* embedding to take advantage of `qbsolv`'s ability to execute QMIs that are larger than the physical topology.  Similarly, `--format=minizinc` writes pre-embedding output.  The `--always-embed` option tells QMASM to embed the problem on the underlying hardware before `qbsolv` and MiniZinc produce their output.  Extra arguments can be passed to `qbsolv` or MiniZinc with `--extra-args`.

One can estimate how large a system would be needed to embed a problem by defining larger topologies with `--topology-file`.  The `qmasm-gen-*` scripts in QMASM's [`extras` directory](https://github.com/lanl/qmasm/tree/master/extras) can help produce topology files.

Although QMASM requires D-Wave Systems's proprietary SAPI library to embed problems in the physical topology and to execute QMIs, the program can be run with `--format=qbsolv` or `--format=qmasm` even without SAPI.  In the former case, D-Wave's [open-source `qbsolv` tool](https://github.com/dwavesystems/qbsolv) can be used to execute the generated code on an ordinary, classical computer.
