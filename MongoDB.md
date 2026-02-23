# MongoDB (Implement NoSQL Database with MongoDB)
* 4 days

## Software requirement
* Docker
* VS Code

## Day 1: Installation, Configuration, and Basic Operations
* Focus: Setting the foundation and understanding the operational environment

* Introduction to MongoDB Architecture
  * NoSQL vs. Relational Databases
  * BSON data format and Document model
* Environment Setup
  * Installing MongoDB on Docker
  * Understanding the directory structure (dbPath, logPath)
  * Core Configuration
    * Working with the mongod.conf YAML file
    * Network binding, security settings, and port management
* The MongoDB Shell (mongosh)
  * Basic CRUD operations
  * Administrative commands and helper functions
* Workshop 
  * Performing a clean installation and hardening with basic authentication

## Day 2: Indexing Strategies and Query Optimization
Focus: Mastering query execution and performance tuning.

* Introduction to Indexing
  * How the WiredTiger storage engine uses indexes
  * Default _id index and storage mechanics
*Index Types
  * Single field, Compound, and Multi-key indexes
  * Specialized indexes: TTL, Text, Geospatial, and Hashed
* Analyzing Performance
  * Using .explain("executionStats") to identify "COLLSCAN" vs "IXSCAN"
  * The Query Optimizer and Winning Plans
* Index Maintenance
  * Hidden indexes and Rolling index builds
  * Identifying and removing redundant indexes
* Workshop 
  * Building a compound index to optimize a slow-running complex query

## Day 3: Replication and High Availability
* Focus: Ensuring data durability and mastering the Skills of Replication


## Day 4: Sharding, Backup, and Monitoring
* Focus: Scaling horizontally and operational excellence