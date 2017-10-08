# Stragglers Report for MPI4py based on the RMSD use case

## Introduction

This report will include experiment results and incites for the reasons of the straggling tasks that are being observed in the execution of RMSD through [MPI4py](https://mpi4py.readthedocs.io/en/stable/). MPI4py is a python wrapper that allows multiprocessing in python while the communication is done with MPI.

In order to understand the execution details of the MPI4py implementation, I used the probes provided from Mahzad as well as [Tau profiler](http://www.cs.uoregon.edu/research/tau/home.php). The Tau profiler provides profiling information for parallel applications written in C, C++, Java, Fortan and Python. In addition it provides a wrapper for profiling Spark applications.

## Related Work

Understanding the overheads and behavior of MPI4py requires as well an understanding of the studies that exist. Ross Smith [1] executed the Graph 500 benchmark and Fast Correlation-based Filter with a MPI4py and a compiled version. For the compiled versions, any multithreaded was deactivated, so that it can be comparable with Python. In his findings, the python implementation was slower at least one or two orders of magnitude. Another interesting finding was that HDF% read time was smaller with the Python implementation up to 4 ranks. For 8 ranks and above, there was very small, if any improvement in the read time. Bickel et al.[2] show that implementation of MPI programs via Python and MPI4py can be up to 2 times slower than their C implementations. 

## MPI4Py Implementation

The MPI4py implementation was used and measured with 2 versions. Both execute over a trajectory of 2.5M frames of 3341 atoms per frame. The difference between the versions is that the first generates the atom position by utilizing the numpy random number generator and the second reads an XTC file of approximately 30GBs. The XTC file as the same number and size of frames as the random generated.

Both versions are load balancing the execution between the number of processes that are been spawned and execute the same function. A significant difference between the two is that the implementation with I/O uses rank 0 to copy and create and copy of the trajectory file. Each process reads the trajectory frames that will use to execute. The result is then gathered to rank 0.

In addition, each implementation was run by using only the physical cores of Wrangler's node. For reference, each node on Wrangler has 24 physical and 2 threads per core. The setup of this scenario was executed from 24 processes up to 168. That is essentially 1 up to 7 nodes. 

### Analysis of the implementation without I/O

In all cases, as the figures below show, there are at least two ranks per node, one per socket, that needed significantly more time that all the other. Because the figures show the inclusive time (the time in that function including the time spent from the functions called from that function) of the block_rmsd function, we understand that the reason for the delays is computational. 

![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/24.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/48.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/72.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/96.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/120.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/144.jpg)
![](https://github.com/radical-experiments/midas_exps/blob/master/RMSD-MDAnalysis/mpi4py/168.jpg)

### References
[1]: Ross Smith, Performance of MPI Codes Written in Python with NumPy and mpi4py, PyHPC2016, November 2016

[2]: Matti Bickel, Adrian Knoth and Mladen Berekovic, Evaluation of Interpreted Languages with Open MPI, EuroMPI 2011