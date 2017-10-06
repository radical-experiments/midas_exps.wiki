# Stragglers Report for MPI4py based on the RMSD use case

## Introduction

This report will include experiment results and incites for the reasons of the straggling tasks that are being observed in the execution of RMSD through [MPI4py](https://mpi4py.readthedocs.io/en/stable/). MPI4py is a python wrapper that allows multiprocessing in python while the communication is done with MPI.

In order to understand the execution details of the MPI4py implementation, I used the probes provided from Mahzad as well as [Tau profiler](http://www.cs.uoregon.edu/research/tau/home.php). The Tau profiler provides profiling information for parallel applications written in C, C++, Java, Fortan and Python. In addition it provides a wrapper for profiling Spark applications.

## Related Work


## MPI4Py Implementation

The MPI4py implementation was used and measured with 2 versions. Both execute over a trajectory of 2.5M frames of 3341 atoms per frame. The difference between the versions is that the first generates the atom position by utilizing the numpy random number generator and the second reads an XTC file of approximately 30GBs. The XTC file as the same number and size of frames as the random generated.

Both versions are load balancing the execution between the number of processes that are been spawned and execute the same function. A significant difference between the two is that the implementation with I/O uses rank 0 to copy and create and copy of the trajectory file. Each process reads the trajectory frames that will use to execute. The result is then gathered to rank 0.

The following figures show the strong scaling of the two versions on Wrangler.