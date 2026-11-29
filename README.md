## Uber Pickup Clustering with PySpark

A team project where we clustered Uber pickups in New York City (2014) by
location to find the busiest pickup areas and times.

Instead of running Spark on one machine, we built our own Spark cluster from
our 3 laptops, with one laptop as the master and the other two as workers,
and ran the whole analysis on it.

**What we did**
- Connected 3 laptops into one Spark standalone cluster (1 master, 2 workers)
- Loaded the Uber pickup data into Spark DataFrames
- Grouped pickups into 8 location clusters using K-means and Bisecting K-means (Spark MLlib)
- Used Spark SQL to find pickups by hour, by cluster, by day of week and by time of day
- Mapped the cluster centers and pickup hotspots with Folium

**Files**
- [uber_pickup_clustering.ipynb](uber_pickup_clustering.ipynb): the full analysis (clustering, Spark SQL queries, maps)
- [spark_cluster_test.ipynb](spark_cluster_test.ipynb): connects to the master laptop and runs a test job on the cluster
- [data_loading.ipynb](data_loading.ipynb): loads the merged pickup data into Spark
- [data/](data): Uber pickup data from 2014, gzip compressed (pandas and Spark can read .csv.gz files directly)

**Team:** [Vamsi Bhogaraju](https://github.com/vamsibhogaraju),
[Sathya Santosh](https://github.com/SathyaSantosh77), [Sai Vishal](https://github.com/saivishal123)

Original repo: [SathyaSantosh77/Uber-Data-Analysis-Pyspark](https://github.com/SathyaSantosh77/Uber-Data-Analysis-Pyspark)

**Data source:** [Uber Pickups in New York City](https://www.kaggle.com/datasets/fivethirtyeight/uber-pickups-in-new-york-city) (FiveThirtyEight)
