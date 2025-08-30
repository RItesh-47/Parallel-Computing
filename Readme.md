# Parallel Extrema Detection in 3D Time-Series Data

[cite_start]This project implements a parallel solution using MPI to efficiently find local minima, local maxima, global minimum, and global maximum in a 3D volume time-series dataset[cite: 11].

---

## How the Code Works

[cite_start]The implementation is designed for high-performance computing and focuses on minimizing I/O bottlenecks and communication overhead[cite: 288]. [cite_start]The core strategy involves partitioning the 3D data volume among multiple processes and having them work in parallel[cite: 12].

### Key Components

* **3D Domain Decomposition**: The entire 3D data volume is divided into smaller subdomains along the X, Y, and Z axes. [cite_start]Each MPI process is assigned a unique subdomain to work on for all time steps[cite: 12, 13].

* **Leader-Based I/O**: To avoid the bottleneck of a single process reading the entire file, a **leader-based I/O** strategy is used. A subset of processes (leaders) reads distinct portions of the input file in parallel. [cite_start]Each leader then distributes its data to a small group of nearby processes[cite: 20, 21, 22]. [cite_start]This balances the load and improves scalability compared to serial or fully parallel I/O[cite: 23, 26].

* **Ghost Cell Exchange**: To correctly find local extrema at the boundaries of each subdomain, processes need data from their immediate neighbors. [cite_start]This is achieved by exchanging "ghost cells"—a layer of data from the boundary of an adjacent subdomain[cite: 27]. This exchange is optimized using:
    * [cite_start]**MPI Derived Datatypes**: Custom datatypes are created to represent the 2D planes of data being exchanged, which avoids the need for manual data packing and unpacking[cite: 30].
    * [cite_start]**Non-blocking Communication**: `MPI_Isend` and `MPI_Irecv` are used to overlap communication with computation, reducing process idle time[cite: 31, 33].

* [cite_start]**Extrema Detection**: Each process iterates through its local subdomain and its received ghost cells to find local minima and maxima by comparing each point to its six direct neighbors[cite: 55, 56].

* [cite_start]**Global Reduction**: After local computations are complete, MPI Reduce operations are used to sum the counts of local extrema and find the overall global minimum and maximum values across all processes for each time step[cite: 62, 63]. [cite_start]The final, aggregated results are written to an output file by a single process (rank 0)[cite: 68].


---

## How to Compile and Run

Follow these steps to compile the source code and execute the test runs.

### 1. Compilation

[cite_start]Compile the C source file (`final_submission.c`) using an MPI C compiler wrapper[cite: 70]:

```bash
mpicc -o executable final_submission.c