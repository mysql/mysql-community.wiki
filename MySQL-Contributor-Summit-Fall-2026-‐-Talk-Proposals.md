This page contains the proposal submissions received so far for the MySQL Contributor Summit Fall 2026, taking place on November 4–5. The goal is to review the proposed topics, identify possible collaboration opportunities, align related discussions, and help shape the overall structure and focus areas of the summit.


## Category: AI & Cloud

### Intel:
* Title: Bringing SVS's Graph-Based Vector Search to MySQL
* URL: https://github.com/mysql/mysql-community/issues/116
* Abstract: As MySQL builds out native vector search, this session introduces Vamana, the graph-based ANN algorithm at the core of Intel's open source Scalable Vector Search (SVS) library, already adopted by systems like Redis, Milvus, and OpenSearch, and proposes it as an additional graph-based indexing option for the community's ongoing vector search work.
* Short Description of the Feature: This proposal explores Intel SVS’s Vamana graph-based approximate nearest-neighbor (ANN) algorithm as an additional implementation of MySQL’s emerging VectorIndex interface. It would complement the proposed tree-based vector index and help evaluate a graph-based option for native vector similarity search in MySQL, including integration considerations with the existing storage engine.


### Oracle:
* Title: Evolving MySQL VECTOR Support: Native Indexing and Similarity Search
* URL: TBD
* Abstract: This talk explores a proposed approach to extending MySQL VECTOR support with native vector indexing, distance and similarity functions, and approximate nearest neighbor (ANN) search. We will discuss the design goals, implementation options, and trade-offs involved in supporting efficient vector retrieval alongside transactional data. The aim is to enable ACID-compliant AI retrieval workloads directly within MySQL and reduce reliance on an external vector database.
* Short Description of the Feature: TBD


### Percona:
* Title: DISTANCE() Functions for the VECTOR Data Type
* URL: https://github.com/mysql/mysql-server/pull/860
* Abstract: This PR adds DISTANCE(a, b, metric) (alias VECTOR_DISTANCE(a, b, metric)) for the VECTOR type, supporting five metrics: EUCLIDEAN, EUCLIDEAN_SQUARED, MANHATTAN, COSINE, and DOT. The distance kernels are SIMD-accelerated (AVX-512F, AVX2, SSE4.2, NEON) with a scalar fallback. The best available implementation is selected at startup, and all tiers return bit-identical results.
* Short Description of the Feature: This proposal adds DISTANCE() / VECTOR_DISTANCE() functions for MySQL VECTOR values, supporting common similarity metrics including Euclidean, Manhattan, Cosine, and Dot Product. The implementation uses SIMD acceleration with portable, bit-identical results across supported CPU architectures, enabling efficient vector similarity search directly in SQL.


## Category: Developer / DBA Experience

### Booking.com:
* Title: Replication group keeps running if primary is among 50% surviving quorum
* URL: https://github.com/mysql/mysql-community/issues/159
* Abstract: The presentation will cover the current limitation of Group Replication in two-region deployments, where failure of one region prevents the group from continuing, and explore a proposed solution that would allow the surviving half to continue in specific situations when the current primary remains available. The session will also discuss the motivation, benefits, and safeguards needed to avoid issues such as split-brain.
* Short Description of the Feature: A proposal to allow a single-primary Group Replication group to continue operating when exactly half of the members remain available, provided the current primary is part of the surviving half. The goal is to improve resilience for two-region deployments while avoiding split-brain and preserving controlled primary election behavior.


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


## Category: Extensibility / Ecosystem

### MariaDB:
* Title: Marina, the signed plugin catalog for any M-Ecosystem Server: browse verified plugins and components, install them from SQL... and more
* URL: https://github.com/mysql/mysql-community/issues/153
* Abstract: Installing a third-party plugin into a database server means loading native code into its process, so where that code came from and whether it can be trusted matters. Marina Server is an open-source catalog server from the MariaDB Foundation that publishes MariaDB plugins and MySQL components in a catalog checked with SHA-256 checksums and signed with Minisign. The session covers trusted catalogs, installation and upgrades from SQL, combining multiple catalogs, private distribution for air-gapped environments, and fleet management.
* Short Description of the Feature: Marina proposes a standardized way to discover and manage MySQL plugins and components, and MariaDB plugins, through signed extension catalogs. It would allow DBAs and developers to verify compatibility and provenance, then install, upgrade, or remove extensions directly from SQL. The proposal also covers trusted catalog signing, compatibility metadata, private and air-gapped deployments, and simpler lifecycle management for third-party extensions.


### Oracle:
* Title: UDT support via extension framework in MySQL - Update
* URL: TBD
* Abstract: TBD
* Short Description of the Feature: TBD


### TidesDB:
* Title: MySQL Package & Extension Manager
* URL: https://github.com/mysql/mysql-community/issues/144
* Abstract: What if adding a MySQL extension were as simple as running one SQL statement? MySQL can be extended in many ways, but there is currently no distribution mechanism, so out-of-tree extensions require rebuilding the full server from source at the precise version. The proposed package manager would treat engines, functions, audit and authentication plugins, and components as installable packages that are versioned, kept up to date, checked against the running server, and verified before loading.
* Short Description of the Feature: A proposal to simplify how MySQL extensions are installed and maintained through a new package management layer. It introduces SQL-based installation and updates, compatibility validation, dependency handling, package verification, and upgrade checks for plugins, storage engines, functions, and components.


### VillageSQL:
* Title: Open source the full MySQL test suite and QA tooling, not only MTR
* URL: https://github.com/mysql/mysql-community/issues/156
* Abstract: Oracle publishes the MySQL Test Framework (MTR), but part of the testing that qualifies a MySQL release is not in the public source tree. The public mysql-test-run.pl loads code from an internal directory that the tree does not contain, and release test collections run suites that are not publicly available. This proposal asks Oracle to open source the test suites, harnesses, and QA tools used to qualify a Community Server release so contributors, distributions, and downstream builds can run the same tests and reproduce Oracle's results.
* Short Description of the Feature: This proposal asks Oracle to open source the full MySQL release qualification test suites, harnesses, and QA tooling, not only the public MTR framework. The goal is to let contributors, distributions, and downstream builds run the same tests used for Community Server releases, reproduce results more reliably, and improve the quality of community contributions.


## Category: Performance & Observability

### Oracle:
* Title: Cascading Read Replicas for InnoDB Cluster
* URL: https://github.com/mysql/mysql-community/issues/149
* Abstract: Cascading Read Replicas could increase read capacity while reducing WAN traffic and replication load on InnoDB Cluster members. This session will introduce the proposed support in MySQL Shell's AdminAPI and MySQL Router and discuss the initial scope, operational questions such as upstream failures and lag, and how others can contribute.
* Short Description of the Feature: This proposal would allow a managed Read Replica to replicate from another Read Replica within an InnoDB Cluster topology. The goal is to increase read capacity while reducing WAN traffic and replication load on Cluster members, with MySQL Shell’s AdminAPI and MySQL Router providing topology management, health monitoring, lag visibility, and routing support.

### Oracle:
* Title: Modernising MySQL CDC: Readable Changes and Native Parallel Replay
* URL: https://bugs.mysql.com/bug.php?id=121530
* Abstract: MySQL's binary log records changes for replication and recovery and provides the foundation for CDC. This session explores extending mysqlbinlog to expose a readable, lossless representation of recorded changes that applications can interpret while preserving the information needed for native replay. The proposed stream would expose row changes and structured schema-change information, preserve transaction boundaries and GTID identity, and support native parallel replay through MySQL's existing event-application machinery.
* Short Description of the Feature: A proposal to expose MySQL binary log changes in a structured, application-readable format that can also be replayed natively through MySQL’s replication applier. The feature would preserve transaction boundaries, GTID identity, schema changes, and native row-application semantics while simplifying CDC consumption and replay workflows.

### Oracle:
* Title: Retiring Obsolete GTIDs in MySQL: A DBA’s Perspective (Backup talk, will be presented next Summit)
* URL: https://bugs.mysql.com/bug.php?id=120460
* Related URL: https://github.com/mysql/mysql-server/issues/822
* Abstract: This session introduces the proposed online, two-step workflow for retiring obsolete transaction source identifiers (TSIDs) from GTID_EXECUTED and GTID_PURGED, along with an overview of the high-level design behind the feature. It will cover how DBAs prepare their replication topology, verify readiness, and safely complete the retirement while normal application reads and writes continue, including safeguards for replication, backup, and recovery.
* Short Description of the Feature: This proposal introduces a safe, online, staged process for retiring obsolete server identities from MySQL GTID state. It would let DBAs remove stale GTID history while preserving replication, backup, recovery, failover, and consistency semantics, reducing GTID metadata bloat and operational complexity.

### Oracle:
* Title: Restoring NUMA Performance scale, and improvement
* URL: https://github.com/buildup-db/mysql-server-RP
* Abstract: Going forward, improvements in server performance are expected to rely on multiplying CPU cores using NUMA. However, in some cases, performance scaling in NUMA environments declined between versions 5.7 and 8.0, and this issue has persisted through the current version. This session will explain work applied to MySQL 8.4 based on earlier research and further efforts to improve NUMA performance scaling.
* Short Description of the Feature: A proposal to improve MySQL performance scaling on NUMA systems by addressing regressions observed since MySQL 8.0 and applying further optimizations in MySQL 8.4. The work focuses on improving scalability as CPU core counts increase across NUMA nodes.
* Note: A specific related GitHub Issue, PR, or Bug ID is still TBD.


### Percona:
* Title: Optimization for InnoDB buffer pool LRU mutex contention
* URL: https://github.com/mysql/mysql-community/issues/155
* Pull Request: https://github.com/mysql/mysql-server/pull/859
* Bug: https://bugs.mysql.com/bug.php?id=121532
* Abstract: On I/O-bound workloads, every physical page read in InnoDB, both synchronous reads and read-ahead, is serialized on the per-instance buffer pool LRU_list_mutex. The same mutex is used by eviction scans, the page cleaner's LRU flushing, and purge when it sets a buffer pool watch. This talk covers two changes ported upstream from Percona Server for MySQL: narrowing the mutex scope so reads of pages in different page hash cells can be set up concurrently, and fixing an inverted old/young check in LRUItr::start() that caused repeated LRU rescanning.
* Short Description of the Feature: This proposal optimizes InnoDB buffer pool LRU handling to reduce mutex contention and unnecessary repeated scanning during I/O-bound workloads. It narrows the scope of the LRU_list_mutex so page reads can proceed more concurrently and fixes an LRU iterator bug that caused repeated rescanning, improving throughput and scalability under high concurrency.


## Category: TBD / Awaiting Details

### Alibaba:
* Title: TBD
* URL: TBD
* Abstract: TBD
* Short Description of the Feature: TBD


* Title: TBD
* URL: TBD
* Abstract: TBD
* Short Description of the Feature: TBD