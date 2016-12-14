Synopsis
--------

`qmasm` [`-h`] [`-v`] [`-r`] [`-o` *file*] [`-f` {`qubist`,`dw`,`qbsolv`,`qmasm`,`minizinc`}] [`-O`] [`-p` *pin*] [`-a`] [`-C` *neg_num*] [`-P` *neg_num*] [`-q`] [`-s` *pos_int*] [`--anneal-time`=*pos_int*] [`--spin-revs`=*pos_int*] [`--postproc`={`""`,`sampling`,`optimization`}] [*input* [*input* …]]

Positional arguments
--------------------
<dl>
  <dt>input</dt>
  <dd>file from which to read a symbolic QMI</dd>
</dl>

Optional arguments
------------------
<dl>
  <dt>-h, --help</dt>
  <dd>show this help message and exit</dd>

  <dt>-v, --verbose</dt>
  <dd>increase output verbosity (can be specified repeatedly)</dd>

  <dt>-r, --run</dt>
  <dd>run the generated QMI</dd>

  <dt>-o <i>file</i>, --output=<i>file</i></dt>
  <dd>file to which to write weights and strengths</dd>

  <dt>-f {qubist,dw,qbsolv,qmasm,minizinc}, --format={qubist,dw,qbsolv,qmasm,minizinc}</dt>
  <dd>output-file format</dd>

  <dt>-O</dt>
  <dd>Optimize the layout (i.e., use fewer unit cells)</dd>

  <dt>-p <i>pin</i>, --pin=<i>pin</i></dt>
  <dd>pin a set of qubits to a set of true or false values</dd>

  <dt>-a, --all-solns</dt>
  <dd>output all solutions, not just those at the minimal energy level (implied by `-v -v`)</dd>

  <dt>-C <i>neg_num</i>, --chain-strength <i>neg_num</i></dt>
  <dd>negative-valued chain strength (default: automatic)</dd>

  <dt>-P <i>neg_num</i>, --pin-strength <i>neg_num</i></dt>
  <dd>negative-valued pin strength (default: automatic)</dd>

  <dt>-q, --qubo</dt>
  <dd>treat inputs as QUBOs rather than Ising systems</dd>

  <dt>-s <i>pos_int</i>, --samples <i>pos_int</i></dt>
  <dd>specify the number of samples to take (default: 1000)</dd>

  <dt>--anneal-time=<i>pos_int</i></dt>
  <dd>specify the annealing time in microseconds (default: 20)</dd>

  <dt>--spin-revs=<i>pos_int</i></dt>
  <dd>specify the number of spin-reversal transforms to perform (default: 0)</dd>

  <dt>--postproc={"",sampling,optimization}</dt>
  <dd>specify the type of postprocessing to perform (default: none)</dd>
</dl>

Discussion
----------

The `--pin` option takes the same sort of `:=` arguments described in the [file-format documentation](File-format), for example `--pin="good := TRUE"`.  The `--pin` option can be specified repeatedly, and each use can include multiple assignments, as in `--pin="A B C D E := 1 1 0 0 1"`.

The `-O` option causes QMASM to compile the program slower than normal because it repeatedly attempts to pack the qubits into as few unit cells as necessary.

In the current implementation, `--format=qbsolv` outputs a QUBO in `qbsolv` format *before* embedding to take advantage of `qbsolv`'s ability to execute QMIs that are larger than the physical topology.
