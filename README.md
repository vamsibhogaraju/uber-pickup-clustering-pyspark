## Uber Pickup Clustering with PySpark

A team project where we clustered Uber pickups in New York City (2014) by
location to find the busiest pickup areas and times.

Instead of running Spark on one machine, we set up our own Spark cluster
across our 3 laptops and ran the whole analysis on it.

**What we did**
- Connected 3 laptops into one Spark standalone cluster
- Loaded the Uber pickup data into Spark DataFrames
- Grouped pickups into 8 location clusters using K-means and Bisecting K-means (Spark MLlib)
- Used Spark SQL to find pickups by hour, by cluster, by day of week and by time of day
- Mapped the cluster centers and pickup hotspots with Folium

The full analysis is in [uber_pickup_clustering.ipynb](uber_pickup_clustering.ipynb).

**Team:** [Vamsi Bhogaraju](https://github.com/vamsibhogaraju),
[Sathya Santosh](https://github.com/SathyaSantosh77), [Sai Vishal](https://github.com/saivishal123)

Original repo: [SathyaSantosh77/Uber-Data-Analysis-Pyspark](https://github.com/SathyaSantosh77/Uber-Data-Analysis-Pyspark)

**Data:** [Uber Pickups in New York City](https://www.kaggle.com/datasets/fivethirtyeight/uber-pickups-in-new-york-city) (FiveThirtyEight)
