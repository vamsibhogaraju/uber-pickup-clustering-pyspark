## Uber Pickup Clustering with PySpark

Distributed analysis of 2014 New York City Uber pickup data to identify
high-demand pickup zones and peak times.

The analysis runs on a 3-node Apache Spark standalone cluster (1 master node,
2 worker nodes) that the team configured and deployed locally on its own
machines over a local network, rather than on a single machine or a cloud service.

**Overview**
- Deployed and configured a local 3-node Spark standalone cluster (1 master, 2 workers) over a local network
- Ingested the Uber pickup data into Spark DataFrames
- Segmented pickups into 8 geographic clusters using K-means and Bisecting K-means (Spark MLlib)
- Analyzed pickup volume by hour, cluster, day of week and time of day with Spark SQL
- Visualized cluster centroids and pickup hotspots on interactive maps with Folium

**Repository contents**
- [uber_pickup_clustering.ipynb](uber_pickup_clustering.ipynb): full analysis (clustering, Spark SQL queries, maps)
- [spark_cluster_test.ipynb](spark_cluster_test.ipynb): validates the connection to the Spark master and runs a test job across the cluster
- [data_loading.ipynb](data_loading.ipynb): loads the merged pickup dataset into Spark
- [data/](data): 2014 Uber pickup data, gzip compressed (readable directly by pandas and Spark)

**Team:** [Vamsi Bhogaraju](https://github.com/vamsibhogaraju),
[Sathya Santosh](https://github.com/SathyaSantosh77), [Sai Vishal](https://github.com/saivishal123)

**Original repository:** [SathyaSantosh77/Uber-Data-Analysis-Pyspark](https://github.com/SathyaSantosh77/Uber-Data-Analysis-Pyspark)

**Data source:** [Uber Pickups in New York City](https://www.kaggle.com/datasets/fivethirtyeight/uber-pickups-in-new-york-city) (FiveThirtyEight)
