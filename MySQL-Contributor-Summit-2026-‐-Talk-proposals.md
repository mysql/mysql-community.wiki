This page contains the proposal submissions received so far for the MySQL Contributor Summit Fall 2026, taking place online on November 4–5, 2026. The goal is to review the proposed topics, identify possible collaboration opportunities, align related discussions, and help shape the overall structure and focus areas of the summit.


## Category: AI & Cloud

### Intel:
* Title: Bringing SVS's Graph-Based Vector Search to MySQL
* URL: https://github.com/mysql/mysql-community/issues/116
* Abstract: As MySQL builds out native vector search, this session introduces Vamana, the graph-based ANN algorithm at the core of Intel's open source Scalable Vector Search (SVS) library, already adopted by systems like Redis, Milvus, and OpenSearch, and proposes it as an additional graph-based indexing option for the community's ongoing vector search work.
* Short Description of the Feature: This proposal explores Intel SVS’s Vamana graph-based approximate nearest-neighbor (ANN) algorithm as an additional implementation of MySQL’s emerging VectorIndex interface. It would complement the proposed tree-based vector index and help evaluate a graph-based option for native vector similarity search in MySQL, including integration considerations with the existing storage engine.


### Oracle:
* Title: Evolving MySQL VECTOR Support: Native Indexing and Similarity Search
* URL: https://bugs.mysql.com/bug.php?id=120425
* Abstract: This talk explores a proposed approach to extending MySQL VECTOR support with native vector indexing, distance and similarity functions, and approximate nearest neighbor (ANN) search. We will discuss the design goals, implementation options, and trade-offs involved in supporting efficient vector retrieval alongside transactional data. The aim is to enable ACID-compliant AI retrieval workloads directly within MySQL and reduce reliance on an external vector database.
* Short Description of the Feature: This proposal extends MySQL VECTOR support with native vector indexing, similarity functions, and approximate nearest-neighbor search. The goal is to enable ACID-compliant vector storage and efficient similarity search directly in MySQL, allowing transactional data and AI retrieval workloads to run in the same system without requiring an external vector database.


### Percona:
* Title: DISTANCE() Functions for the VECTOR Data Type
* URL: https://github.com/mysql/mysql-server/pull/860
* Abstract: This PR adds DISTANCE(a, b, metric) (alias VECTOR_DISTANCE(a, b, metric)) for the VECTOR type, supporting five metrics: EUCLIDEAN, EUCLIDEAN_SQUARED, MANHATTAN, COSINE, and DOT. The distance kernels are SIMD-accelerated (AVX-512F, AVX2, SSE4.2, NEON) with a scalar fallback. The best available implementation is selected at startup, and all tiers return bit-identical results.
* Short Description of the Feature: This proposal adds DISTANCE() / VECTOR_DISTANCE() functions for MySQL VECTOR values, supporting common similarity metrics including Euclidean, Manhattan, Cosine, and Dot Product. The implementation uses SIMD acceleration with portable, bit-identical results across supported CPU architectures, enabling efficient vector similarity search directly in SQL.


### Google:
* Title: Invoking AI models from MySQL
* URL: https://github.com/mysql/mysql-community/issues/158
* Abstract: MySQL 9.x introduced the native VECTOR data type, and current proposals plan to introduce vector indexing and ANN search. To leverage vector functionalities, users would currently need external pipelines to generate embeddings for their table data. This talk provides a high-level overview of use cases and potential implementation options for generating embeddings and invoking models directly from MySQL, including in-database generative AI use cases such as RAG.
* Short Description of the Feature: This proposal adds native support for invoking AI models directly from MySQL through SQL functions. It would allow users to generate embeddings and perform model inference or LLM calls in-database, reducing the need for external pipelines while supporting use cases such as vector search, classification, summarization, and RAG.


## Category: Developer / DBA Experience

### Oracle:
* Title: AdminAPI as an importable Python module
* URL: https://github.com/mysql/mysql-community/issues/147
* Abstract: Making MySQL Shell's AdminAPI importable in Python would let automation tools manage MySQL topologies such as InnoDB Cluster and ClusterSet without launching a separate MySQL Shell process. This session will outline how the module could reuse the existing implementation and discuss the initial scope and how others can contribute.
* Short Description of the Feature: This proposal would make MySQL Shell’s AdminAPI available as an importable Python module, allowing developers and DBAs to manage InnoDB Cluster, ClusterSet, ReplicaSet, and Read Replicas directly from Python applications. It would simplify automation by removing the need to launch MySQL Shell as a separate process while reusing the existing AdminAPI implementation.


### Oracle:
* Title: MySQL Router draining for maintenance and upgrades
* URL: https://github.com/mysql/mysql-community/issues/148
* Abstract: Router draining would let DBAs prepare a Router for maintenance or upgrades by stopping new connections while allowing existing client connections to finish. This session will explain the proposed draining workflow, including optional automatic shutdown, and discuss how contributors can help implement it in MySQL Router and MySQL Shell's AdminAPI.
* Short Description of the Feature: This proposal adds a draining mode to MySQL Router so DBAs can stop new client connections while allowing existing sessions to finish before maintenance or upgrades. MySQL Shell's AdminAPI would provide controls to start, monitor, and cancel draining, with an option to shut down the Router automatically after draining completes.


### Booking.com:
* Title: Replication group keeps running if primary is among 50% surviving quorum
* URL: https://github.com/mysql/mysql-community/issues/159
* Abstract: This presentation explores the current limitation of Group Replication in two-region deployments, where failure of one region prevents the group from continuing, and a proposed approach that could allow the surviving half to continue when the current primary remains available. The session will discuss the motivation, benefits, and safeguards required to avoid split-brain.
* Short Description of the Feature: A proposal to allow a single-primary Group Replication group to continue operating when exactly half of the members remain available, provided the current primary is part of the surviving half. The goal is to improve resilience for two-region deployments while avoiding split-brain and preserving controlled primary election behavior.


### Tencent:
* Title: Statement Outlines as a Component: Safe, Reversible Plan Control for Autonomous MySQL Tuning
* URL: https://bugs.mysql.com/bug.php?id=121550
* Abstract: The server binds optimizer hints to a statement digest and injects them after parsing. A DBA or an external tuning system can then fix a regressed plan without changing the application's SQL or the query result, and can withdraw the fix at once. The server part has two component services, digest post-processing and hint injection, plus a reference component that manages the rules.
* Short Description of the Feature: This proposal introduces statement outlines that bind optimizer hints to a statement digest and inject them after parsing, allowing DBAs or external tuning systems to correct regressed query plans without changing application SQL. The feature is designed to be precise, reversible, and safe, with component services for digest processing and hint injection, plus a reference component for managing outline rules.


## Category: Extensibility / Ecosystem

### TidesDB:
* Title: MySQL Package & Extension Manager
* URL: https://github.com/mysql/mysql-community/issues/144
* Abstract: What if adding a MySQL extension were as simple as running one SQL statement? MySQL can be extended in many ways, but there is currently no distribution mechanism, so out-of-tree extensions require rebuilding the full server from source at the precise version. The proposed package manager would treat engines, functions, audit and authentication plugins, and components as installable packages that are versioned, kept up to date, checked against the running server, and verified before loading. As a bonus, server upgrades no longer break installed engines without a trace.
* Short Description of the Feature: A proposal to simplify how MySQL extensions are installed and maintained through a new package management layer. It introduces SQL-based installation and updates, compatibility validation, dependency handling, package verification, and upgrade checks for plugins, storage engines, functions, and components.


### Oracle:
* Title: UDT support via extension framework in MySQL - Update
* URL: TBD
* Abstract: TBD
* Short Description of the Feature: TBD


### MariaDB:
* Title: Marina, the signed plugin catalog for any M-Ecosystem Server: browse verified plugins and components, install them from SQL... and more
* URL: https://github.com/mysql/mysql-community/issues/153
* Abstract: Installing a third-party plugin into a database server means loading native code into its process, so where that code came from and whether it can be trusted matters. Marina Server is an open-source catalog server from the MariaDB Foundation that publishes MariaDB plugins and MySQL components in a signed catalog. The session covers trusted catalogs, installation and upgrades from SQL, combining multiple catalogs, private distribution for air-gapped environments, and fleet management.
* Short Description of the Feature: Marina proposes a standardized way to discover and manage MySQL plugins and components, and MariaDB plugins, through signed extension catalogs. It would allow DBAs and developers to verify compatibility and provenance, then install, upgrade, or remove extensions directly from SQL. The proposal also covers trusted catalog signing, compatibility metadata, private and air-gapped deployments, and simpler lifecycle management for third-party extensions.


### VillageSQL:
* Title: Open source the full MySQL test suite and QA tooling, not only MTR
* URL: https://github.com/mysql/mysql-community/issues/156
* Abstract: Oracle publishes the MySQL Test Framework (MTR), but part of the testing that qualifies a MySQL release is not in the public source tree. This proposal asks Oracle to open source the test suites, harnesses, and QA tools used to qualify a Community Server release so contributors, distributions, and downstream builds can run the same tests and reproduce Oracle's results.
* Short Description of the Feature: This proposal asks Oracle to open source the full MySQL release qualification test suites, harnesses, and QA tooling, not only the public MTR framework. The goal is to let contributors, distributions, and downstream builds run the same tests used for Community Server releases, reproduce results more reliably, and improve the quality of community contributions.


### Tencent:
* Title: Typed Value Services for Components: Read, Write, Compare and Hash MySQL Values the Way SQL Does
* URL: https://bugs.mysql.com/bug.php?id=121551
* Abstract: A component can read and write MySQL values, but it cannot compare or hash them as SQL does for collations, JSON, DECIMAL, and temporal values. Because of this, component operations such as GROUP BY, DISTINCT, joins, and sorts can produce different results from the server. This talk proposes typed value services that use the server's own semantics.
* Short Description of the Feature: This proposal extends MySQL component value services so components can process SQL values using the same semantics as the server. It adds typed read/write, compare, and hash support for strings, JSON, DECIMAL, and temporal values, enabling component-based operations such as grouping, joins, sorting, and deduplication to behave consistently with MySQL SQL semantics.


### Tencent:
* Title: Pluggable Table Functions, Part 2: Streaming Rows, Rescan Safety and Row Estimates for Component Table Functions
* URL: https://bugs.mysql.com/bug.php?id=121553
* Related URL: https://bugs.mysql.com/bug.php?id=120978
* Abstract: This follows up the August talk. The prototype now runs on 26.7.0 with a complete value and lifetime contract, but every table function is still materialized into a temporary table, and the optimizer assumes two rows. This talk proposes a pull interface (open/next/close) that streams rows and stops at LIMIT, a rescan-safety property on access paths, and a row estimate that the component supplies.
* Short Description of the Feature: This proposal extends pluggable component table functions with streaming row execution, rescan-safety handling, and optimizer row estimates. It allows components to produce rows on demand through an open/next/close interface, avoid unnecessary full materialization, stop work early for LIMIT, and provide the optimizer with more accurate cardinality information.


## Category: Performance & Observability

### Oracle:
* Title: Cascading Read Replicas for InnoDB Cluster
* URL: https://github.com/mysql/mysql-community/issues/149
* Abstract: Cascading Read Replicas could increase read capacity while reducing WAN traffic and replication load on InnoDB Cluster members. This session will introduce the proposed support in MySQL Shell's AdminAPI and MySQL Router and discuss the initial scope, operational questions such as upstream failures and lag, and how others can contribute.
* Short Description of the Feature: This proposal would allow a managed Read Replica to replicate from another Read Replica within an InnoDB Cluster topology. The goal is to increase read capacity while reducing WAN traffic and replication load on Cluster members, with MySQL Shell’s AdminAPI and MySQL Router providing topology management, health monitoring, lag visibility, and routing support.


### Oracle:
* Title: Retiring Obsolete GTIDs in MySQL: A DBA’s Perspective
* URL: https://bugs.mysql.com/bug.php?id=120460
* Related URL: https://github.com/mysql/mysql-server/issues/822
* Abstract: This session introduces the proposed online, two-step workflow for retiring obsolete transaction source identifiers (TSIDs) from GTID_EXECUTED and GTID_PURGED. It will cover how DBAs prepare their replication topology, verify readiness, and safely complete the retirement while normal reads and writes continue, including safeguards for replication, backup, and recovery.
* Short Description of the Feature: This proposal introduces a safe, online, staged process for retiring obsolete server identities from MySQL GTID state. It would let DBAs remove stale GTID history while preserving replication, backup, recovery, failover, and consistency semantics, reducing GTID metadata bloat and operational complexity.
* Note: This session may be dropped if agenda time is limited.


### Oracle:
* Title: Modernising MySQL CDC: Readable Changes and Native Parallel Replay
* URL: https://bugs.mysql.com/bug.php?id=121530
* Abstract: MySQL's binary log records changes for replication and recovery and provides the foundation for CDC. This session explores extending mysqlbinlog to expose a readable, lossless representation of recorded changes that applications can interpret while preserving the information needed for native replay. The proposed stream would expose row changes and structured schema-change information, preserve transaction boundaries and GTID identity, and support native parallel replay.
* Short Description of the Feature: A proposal to expose MySQL binary log changes in a structured, application-readable format that can also be replayed natively through MySQL’s replication applier. The feature would preserve transaction boundaries, GTID identity, schema changes, and native row-application semantics while simplifying CDC consumption and replay workflows.


### Percona:
* Title: Optimization for InnoDB buffer pool LRU mutex contention
* URL: https://github.com/mysql/mysql-community/issues/155
* Pull Request: https://github.com/mysql/mysql-server/pull/859
* Bug: https://bugs.mysql.com/bug.php?id=121532
* Abstract: On I/O-bound workloads, every physical page read in InnoDB is serialized on the per-instance buffer pool LRU_list_mutex. This talk covers two changes ported upstream from Percona Server for MySQL: narrowing the mutex scope so reads of pages in different page hash cells can be set up concurrently, and fixing an inverted old/young check that caused repeated LRU rescanning.
* Short Description of the Feature: This proposal optimizes InnoDB buffer pool LRU handling to reduce mutex contention and unnecessary repeated scanning during I/O-bound workloads. It narrows the scope of the LRU_list_mutex so page reads can proceed more concurrently and fixes an LRU iterator bug that caused repeated rescanning, improving throughput and scalability under high concurrency.


### Alibaba:
* Title: Optimizing Replication Lag for Large Transactions and DDL
* URL: https://github.com/mysql/mysql-community/issues/115
* Abstract: This session explores Binlog Real-Time Replication, a proposed approach to reducing replication lag caused by long-running large transactions and DDL operations. Instead of waiting for a transaction to commit before sending its full binlog to the replica, BRR streams events while the operation is still running and applies them concurrently on the replica.
* Short Description of the Feature: This proposal introduces Binlog Real-Time Replication (BRR), which streams binlog events for large uncommitted transactions and DDL operations to replicas so they can be applied concurrently before the source transaction completes. The goal is to significantly reduce replication lag and prevent large transactions from causing semi-synchronous replication stalls or timeouts.


### Alibaba:
* Title: Parallel InnoDB Redo Recovery
* URL: https://github.com/mysql/mysql-community/issues/157
* Abstract: This session explores a proposed parallel recovery design for InnoDB aimed at reducing startup time after a crash. The approach divides redo into chunks, parses them concurrently, preserves required ordering through an ordered merge stage, and applies independent page work in parallel using a dynamically scheduled worker pool.
* Short Description of the Feature: This proposal adds optional parallel InnoDB redo recovery to reduce crash-recovery time by parsing redo log chunks concurrently, merging them in log order, and applying independent page changes in parallel. The design preserves existing recovery correctness and on-disk formats while allowing systems with available CPU and memory to recover faster.


### Contributor:
* Title: Restoring NUMA Performance scale, and improvement
* URL: https://github.com/buildup-db/mysql-server-RP
* Abstract: Going forward, improvements in server performance are expected to rely on multiplying CPU cores using NUMA. However, in some cases, performance scaling in NUMA environments declined between versions 5.7 and 8.0, and this issue has persisted through the current version. This session will explain work applied to MySQL 8.4 based on earlier research and further efforts to improve NUMA performance scaling.
* Short Description of the Feature: A proposal to improve MySQL performance scaling on NUMA systems by addressing regressions observed since MySQL 8.0 and applying further optimizations in MySQL 8.4. The work focuses on improving scalability as CPU core counts increase across NUMA nodes.
* Note: A specific related GitHub Issue, PR, or Bug ID is still TBD.


### Oracle:
* Title: MySQL Health Monitor - Progress Update
* URL: https://github.com/mysql/mysql-community/issues/34
* Abstract: This brief update covers what was delivered for MySQL 26.10.0 and outlines plans for MySQL 27.1.0 in January 2027.
* Short Description of the Feature: This feature provides a built-in MySQL Health Monitor for on-premises deployments, exposing key system health information such as disk usage, memory pressure, CPU activity, process activity, and resource trends through Performance Schema. It also provides warnings for critical resource conditions to help DBAs detect and address operational issues before they impact server stability.


## Awaiting Details

### Oracle/Harin V./Marc A.:
* Title: TBD
* URL: TBD
* Abstract: TBD
* Short Description of the Feature: TBD