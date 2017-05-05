# Dask Throughput experiments Comet 20 cores vs Comet 24 cores.

The experiments were run 10 times for every node count and process count. The experiments were run on Comet and it compares Dask's throughput from the 20 core case to the 24 core case. This will show us how much do the extra 4 cores per node change the execution. The upper two figures on each node count show the average throughput
of the 10 runs along with their error bars. The two bottom figure show one instance of the experiment so that is more clear what is happening on one run.

## 1 node
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsComet1node.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsComet1node.png)

## 2 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsComet2nodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsComet2nodes.png)

## 3 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsComet3nodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsComet3nodes.png)

## 4 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsCometnodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsComet4nodes.png)

# Conclusions
There is a small change because of the extra 4 cores but not very significant that will show a major difference. We also see here that above 2 nodes there is not much of a gain on Dask's throughput. This means that the scheduler starts to spend more time in the logistics of the execution rather than scheduling tasks. It is somewhat expected since it has to communicate with more worker over the network.
