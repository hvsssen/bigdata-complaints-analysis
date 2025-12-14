# 🚀 Hadoop, Hive & Spark Complaints Analysis Lab

Hey there! This project is all about analyzing city complaints data from three major cities (London, New York, and Paris) using a full Big Data stack. We've set up Hadoop for distributed storage, Hive for data warehousing, and Spark for analytics. Pretty cool, right?

## 🎯 What We Built

We created a complete data pipeline that:
- Stores complaint data from three cities in HDFS (Hadoop's distributed file system)
- Processes and queries the data using Hive
- Runs analytics with Spark to find interesting patterns
- Saves results permanently for future use

## 🏗️ The Tech Stack

Our setup includes these awesome tools running in Docker containers:

- **Hadoop Cluster**: namenode, datanode for distributed storage
- **Hive**: Data warehouse with metastore backed by PostgreSQL
- **Spark**: Master + 2 workers for distributed computing
- **YARN**: Resource manager for handling jobs
- **PostgreSQL**: Two instances (one for Hive metastore, one for general use)

## 📊 The Data

We're working with complaint data from:
- **London**: Anti-social behavior, graffiti, street issues
- **New York**: All five boroughs (Brooklyn, Queens, Manhattan, Bronx, Staten Island)
- **Paris**: Issues organized by arrondissement (numbered districts)

The data includes fields like:
- Complaint type
- Borough/district
- City
- Dates and locations
- Status and descriptions

## 🚀 Getting Started

### Prerequisites
- Docker and Docker Compose installed
- At least 8GB RAM available
- Some patience (containers take a bit to start up!)

### Fire It Up

1. **Start all containers:**
   ```bash
   docker-compose up -d
   ```

2. **Wait for everything to be healthy:**
   ```bash
   docker-compose ps
   ```
   Check that containers show "healthy" status. This might take 2-3 minutes.

3. **Verify the network setup:**
   All containers should be on `enit_lab2_hive_hadoop_net` network for proper communication.

## 📝 What We Actually Did

### Step 1: Load Data into Hive
We created Hive tables to store the complaints data from all three cities. The data is stored in Parquet format (super efficient for analytics!) in HDFS at `/user/spark/complaints_hive`.

### Step 2: Run Spark Analytics
We wrote a Python script (`ComplaintsAnalysis.py`) that:
1. Reads the complaint data from HDFS
2. Finds the top 5 most common complaint types across all cities
3. Analyzes complaint distribution by borough/district
4. Saves results back to HDFS

### Step 3: View the Results
The analysis outputs are stored in HDFS:
- `/user/spark/output/top5_complaint_types/`
- `/user/spark/output/complaints_by_borough/`

## 🎮 Running the Analysis

1. **Connect to Spark master:**
   ```bash
   docker exec -it spark-master bash
   ```

2. **Run the analysis:**
   ```bash
   /spark/bin/spark-submit \
     --master local \
     --driver-memory 4g \
     --executor-memory 2g \
     --executor-cores 2 \
     ComplaintsAnalysis.py
   ```

3. **View results in HDFS:**
   ```bash
   docker exec -it namenode bash
   hdfs dfs -cat /user/spark/output/top5_complaint_types/part-*.csv
   hdfs dfs -cat /user/spark/output/complaints_by_borough/part-*.csv
   ```

## 📈 What We Discovered

### Top 5 Complaint Types (Combined):
1. **ASB Nuisance** - 8,748 complaints (Anti-Social Behaviour)
2. **Objets abandonnés** - 4,906 complaints (Abandoned objects in Paris)
3. **Graffitis** - 1,964 complaints
4. **Propreté** - 1,700 complaints (Cleanliness issues)
5. **Illegal Parking** - 1,630 complaints

### Borough Insights:
- **Brooklyn, NY** leads with 3,230 complaints
- **Westminster, London** has 556 complaints
- **17th arrondissement, Paris** has 835 complaints

Each city shows different patterns - New York focuses on quality of life issues, London on anti-social behavior, and Paris on cleanliness and public space maintenance.

## 🔧 Troubleshooting

### Network Issues?
If Spark can't connect to HDFS, ensure all containers are on the same network:
```bash
docker inspect spark-master --format='{{range $net,$v := .NetworkSettings.Networks}}{{$net}} {{end}}'
```
Should show: `enit_lab2_hive_hadoop_net`

### Containers Not Starting?
Check for port conflicts:
```bash
docker ps -a
```
Remove any old containers with conflicting names:
```bash
docker rm -f <container-name>
```

### Need Fresh Start?
```bash
docker-compose down
docker-compose up -d
```

## 🌐 Accessing UIs

- **Hadoop NameNode**: http://localhost:9870
- **Spark Master**: http://localhost:8079
- **Spark Worker 1**: http://localhost:8081
- **Spark Worker 2**: http://localhost:8082
- **YARN ResourceManager**: http://localhost:8088
- **Hive Server**: Port 10000

## 💾 Data Persistence

All data is stored in Docker volumes and HDFS, so it persists across container restarts. The key directories:
- `datahive/` - Hive metastore data
- `pgdata/` - PostgreSQL data
- HDFS storage within containers (persists via volumes)

## 🎓 What We Learned

This project taught us:
- How distributed storage works with HDFS
- Setting up and using Hive for data warehousing
- Running Spark analytics on large datasets
- Managing complex multi-container Docker environments
- Handling network configuration for distributed systems
- Working with real-world messy data (those Paris CSVs had some formatting issues!)

## 🤝 Contributing

Feel free to fork and experiment! Some ideas:
- Add more analytics (time-based trends, seasonal patterns)
- Include data visualization with tools like Grafana
- Try different Spark configurations for performance
- Add more cities to the comparison

## 📄 License

This is a lab project for learning purposes. Data belongs to the respective city governments.

---

Made with ☕ and a lot of Docker debugging!
