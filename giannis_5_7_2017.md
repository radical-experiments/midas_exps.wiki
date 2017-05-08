# Spark Throughput.
-------------------------------

## Zero workload
A series of experiments were executed with Spark on Stampede, Comet and Wrangler. The experiments had zero workload - ```sleep 0```. In each run a total of 100000 tasks were executed. Spark's Profiler was used to get task start and end time. The next figures shows the Average Throughput at each resource over time for a different node count.

![](https://github.com/radical-experiments/midas_exps/blob/master/Spark/SparkAveThroughputvsNodesvsResource.png)

The following set of figures show the same results but instead of showing the average all 10 tries are plotted.

![](https://github.com/radical-experiments/midas_exps/blob/master/Spark/SparkThroughputvsNodesSt.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/Spark/SparkThroughputvsNodesCo.png)
![](https://github.com/radical-experiments/midas_exps/blob/master/Spark/SparkThroughputvsNodesWr.png)

## Conclusions and insight
As we can see, Spark's scheduler scales correctly. The average throughput is increase the same factor as the increase in the number of cores that it gets on the same resource. If we compare Comet and Wrangler, we will see that in the case of one node Spark executes the same amount of tasks in half the time (Wrangler has twice as many cores per node compared to Comet). That is not the case though if we compare the other node counts between the two resources. Although Wrangler offers twice as much cores, the throughput is not always half. The more detailed figure of Wrangler shows that Spark does not immediately reach a steady state (where the throughput is close to a point). The reason for that may be the large amount of cores on each node, which makes it difficult for the scheduler to monitor everything at the same pace.