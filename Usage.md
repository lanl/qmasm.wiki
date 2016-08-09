    usage: qasm [-h] [-r] [-o FILE] [-f {qubist,dw,qbsolv}] [-p PIN] [-q]
		[-s POS_INT] [-a POS_INT] [-v] [-C NEG_NUM] [-P NEG_NUM] [-O]
		[input [input ...]]

    Assemble a symbolic quantum machine instruction into a numeric one

    positional arguments:
      input                 file from which to read a symbolic QMI

    optional arguments:
      -h, --help            show this help message and exit
      -r, --run             run the generated QMI
      -o FILE, --output FILE
			    file to which to write weights and strengths
      -f {qubist,dw,qbsolv}, --format {qubist,dw,qbsolv}
			    output-file format
      -p PIN, --pin PIN     pin a set of qubits to a set of true or false values
      -q, --qubo            treat inputs as QUBOs rather than Ising systems
      -s POS_INT, --samples POS_INT
			    specify the number of samples to take (default: 1000)
      -a POS_INT, --anneal-time POS_INT
			    specify the annealing time in microseconds (default:
			    20)
      -v, --verbose         increase output verbosity (can be specified
			    repeatedly)
      -C NEG_NUM, --chain-strength NEG_NUM
			    negative-valued chain strength (default: automatic)
      -P NEG_NUM, --pin-strength NEG_NUM
			    negative-valued pin strength (default: automatic)
      -O                    Optimize the layout (i.e., use fewer unit cells)
