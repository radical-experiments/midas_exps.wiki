# Dask Throughput experiments SuperMic vs Comet.

The experiments were run 10 times for every node count and process count. I restricted the total number of cores used on Comet per node, from 24 to 20, so that it would be easier if there is any difference in the execution because of the network of the two resources. The upper two figures on each node count show the average throughput
of the 10 runs along with their error bars. The two bottom figure show one instance of the experiment so that is more clear what is happening on one run.

## 1 node
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsCometSup1node.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsCometSup1node.png)

## 2 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsCometSup2nodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsCometSup2nodes.png)

## 3 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsCometSup3nodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsCometSup3nodes.png)

## 4 nodes
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskAverThputvsProcsCometSup4nodes.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/dask/daskThputvsProcsCometSup4nodes.png)

# Conclusions
These figures tell us that the network differences between SuperMic and Comet do not change the behavior of the framework significantly.