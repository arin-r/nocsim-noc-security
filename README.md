# BookSim2: Hardware Trojan (Black Hole Router) Simulation

This project is a modified version of the BookSim2 Network-on-Chip simulator. It implements a **Black Hole Router (BHR) Attack** at a specific node (Router 5) to study packet loss and network instability.

## Compilation

To build the simulator, you must compile the source code located in the `src` directory.

**Steps:**

1. Navigate to the source directory:
```bash
cd src
```

2. Run the `make` command:
```bash
make
```

*This compiles the C++ files and generates the `booksim` executable inside the `src` folder.*

## Configuration Files

The simulation parameters are stored in `.cfg` files.

* **Location:** Configuration files are stored in the `configs/` directory (e.g., `./configs/attack_run_1.cfg`).

**What is stored here:**
* **Topology:** The shape of the network (e.g., `mesh`, `k=4`, `n=2` defines a 4x4 2D Mesh).
* **Routing Function:** The algorithm used to move packets (e.g., `dim_order` for XY routing).
* **Traffic Pattern:** How data is generated (e.g., `uniform`).
* **Injection Rate:** How heavy the traffic load is (e.g., `0.2`).



## How to Run

From the **root** directory of the project, run the executable pointing to your config file. You can redirect the output to a text file to save the results.

```bash
./src/booksim ./configs/attack_run_1.cfg > ./configs/attack_run_1_results.txt
```
## Interpreting the Output

The output stream provides real-time logs and final statistics. Here is what to look for to verify the attack works:

### Trojan Activity Logs

If the Black Hole Router is active, you will see real-time drop messages in the terminal (or the saved results file):

```text
Trojan at Router 5 DROPPED flit 20762
Trojan at Router 5 DROPPED flit 20926
```
* **Meaning:** The logic injected into `IQRouter::_ReceiveFlits` is successfully intercepting and deleting packets at Router 5.

### Traffic Statistics (The "Blast Radius")

Look for the **Injected** vs. **Accepted** rate in the summary:

```text
Injected packet rate average = 0.199
Accepted packet rate average = 0.1675
```
* **Analysis:** The difference between these numbers (0.199 - 0.1675 = 0.0315) represents the **Packet Loss Rate**. In this example, approximately **15.8%** of packets are being destroyed by the Trojan.

### Network Instability (Success Criteria)

If the attack is successful and severe, the simulation may **crash** or **abort** before finishing:

```text
Average latency for class 0 exceeded 500 cycles. Aborting simulation.
Simulation unstable, ending ...
```
* **Meaning:** The Trojan caused such severe congestion (or data starvation) that the network latency spiked to infinity. This proves the **Denial of Service (DoS)** capability of the attack.

## Result File Content

The simulation statistics are summarized at the end of the execution (stdout) and saved to **`configs/attack_run_1_results.txt`** if you used the redirection command above.

**Key Data Points in the Summary:**

* **Packet latency average:** The time taken for valid packets to arrive.
* **Slowest packet:** The maximum delay observed (useful for worst-case analysis).
* **Rate by Node:** The summary breaks down injection/acceptance per node.
* *Look for:* Nodes near the Trojan (e.g., Node 1, Node 4) often show the lowest `Accepted packet rate` because their data is being eaten by Router 5.



## Cleaning the Build

To remove compiled object files (`.o`) and the executable (useful if you want to rebuild from scratch):

1. Navigate to the source directory:
```bash
cd src
```

2. Run the clean command:
```bash
make clean
```

*This removes `booksim`, `y.tab.c`, `lex.yy.c`, and all `.o` / `.d` files.*