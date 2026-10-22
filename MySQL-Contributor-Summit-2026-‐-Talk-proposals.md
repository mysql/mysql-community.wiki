This page contains the proposal submissions received for the MySQL Contributor Summit Fall 2026, taking place online on November 4–5, 2026. The goal is to review the proposed topics, identify possible collaboration opportunities, align related discussions, and help shape the overall structure and focus areas of the summit.


## Category: AI & Cloud

### Company: Intel
* Title: Bringing SVS's Graph-Based Vector Search to MySQL
* URL: https://github.com/mysql/mysql-community/issues/116
* Abstract: As MySQL builds out native vector search, this session introduces Vamana, the graph-based ANN algorithm at the core of Intel's open source Scalable Vector Search (SVS) library, and proposes it as an additional graph-based indexing option for MySQL's emerging vector search capabilities.
* Short Description of the Feature: This proposal explores Intel SVS’s Vamana graph-based approximate nearest-neighbor (ANN) algorithm as an additional implementation of MySQL’s emerging VectorIndex interface. It would complement the proposed tree-based vector index and help evaluate a graph-based option for native vector similarity search in MySQL, including integration considerations with the existing storage engine.


### Company: Oracle
* Title: Evolving MySQL VECTOR Support: Native Indexing and Similarity Search
* URL: https://bugs.mysql.com/bug.php?id=120425
* Abstract: This talk explores a proposed approach to extending MySQL VECTOR support with native vector indexing, distance and similarity functions, and approximate nearest-neighbor search. It will discuss the design goals, implementation options, and trade-offs involved in supporting efficient vector retrieval alongside transactional data.
* Short Description of the Feature: This proposal extends MySQL VECTOR support with native vector indexing, similarity functions, and approximate nearest-neighbor search. The goal is to enable ACID-compliant vector storage and efficient similarity search directly in MySQL, allowing transactional data and AI retrieval workloads to run in the same system without requiring an external vector database.


### Company: Percona
* Title: DISTANCE() Functions for the VECTOR Data Type
* URL: https://github.com/mysql/mysql-server/pull/860
* Abstract: This proposal adds DISTANCE() / VECTOR_DISTANCE() support for the VECTOR type with common similarity metrics and SIMD-accelerated implementations. The session will cover supported metrics, architecture-specific optimizations, portability, and consistent results across CPU platforms.
* Short Description of the Feature: This proposal adds DISTANCE() / VECTOR_DISTANCE() functions for MySQL VECTOR values, supporting common similarity metrics including Euclidean, Manhattan, Cosine, and Dot Product. The implementation uses SIMD acceleration with portable, bit-identical results across supported CPU architectures, enabling efficient vector similarity search directly in SQL.


### Company: Google
* Title: Invoking AI models from MySQL
* URL: https://github.com/mysql/mysql-community/issues/158
* Abstract: This talk explores ways to invoke AI models directly from MySQL, including generating embeddings and performing model inference without requiring external pipelines. It will cover potential implementation options and use cases such as vector search and in-database generative AI / RAG.
* Short Description of the Feature: This proposal adds native support for invoking AI models directly from MySQL through SQL functions. It would allow users to generate embeddings and perform model inference or LLM calls in-database, reducing the need for external pipelines while supporting use cases such as vector search, classification, summarization, and RAG.


## Category: Developer / DBA Experience

### Company: Oracle
* Title: AdminAPI as an importable Python module
* URL: https://github.com/mysql/mysql-community/issues/147
* Abstract: Making MySQL Shell's AdminAPI importable in Python would let automation tools manage MySQL topologies such as InnoDB Cluster and ClusterSet without launching a separate MySQL Shell process. The session will discuss initial scope, reuse of the existing implementation, and contribution opportunities.
* Short Description of the Feature: This proposal would make MySQL Shell’s AdminAPI available as an importable Python module, allowing developers and DBAs to manage InnoDB Cluster, ClusterSet, ReplicaSet, and Read Replicas directly from Python applications. It would simplify automation by removing the need to launch MySQL Shell as a separate process while reusing the existing AdminAPI implementation.


### Company: Oracle
* Title: MySQL Router draining for maintenance and upgrades
* URL: https://github.com/mysql/mysql-community/issues/148
* Abstract: Router draining would allow DBAs to stop new connections before maintenance or upgrades while allowing existing client sessions to finish. The session will cover the proposed workflow, optional automatic shutdown, and integration with MySQL Shell's AdminAPI.
* Short Description of the Feature: This proposal adds a draining mode to MySQL Router so DBAs can stop new client connections while allowing existing sessions to finish before maintenance or upgrades. MySQL Shell's AdminAPI would provide controls to start, monitor, and cancel draining, with an option to shut down the Router automatically after draining completes.


### Company: Oracle
* Title: Certificate based authentication
* URL: https://github.com/mysql/mysql-community/issues/160
* Abstract: Password rotation can create operational challenges when many applications access the same MySQL database. This proposal introduces SSL certificate-based authentication, allowing users and applications to authenticate using certificates instead of passwords.
* Short Description of the Feature: This proposal introduces certificate-based authentication for MySQL, allowing users to authenticate with SSL certificates instead of passwords. The goal is to simplify credential management for applications and administrators, reduce the operational impact of password rotation, and integrate MySQL authentication with existing certificate management workflows.


### Company: Booking.com
* Title: Replication group keeps running if primary is among 50% surviving quorum
* URL: https://github.com/mysql/mysql-community/issues/159
* Abstract: This presentation discusses the limitation of Group Replication in two-region deployments where losing one region can prevent the group from continuing. It proposes allowing the surviving half to continue in selected cases when the existing primary remains available, while preserving safeguards against split-brain.
* Short Description of the Feature: A proposal to allow a single-primary Group Replication group to continue operating when exactly half of the members remain available, provided the current primary is part of the surviving half. The goal is to improve resilience for two-region deployments while avoiding split-brain and preserving controlled primary election behavior.


### Company: Tencent
* Title: Statement Outlines as a Component: Safe, Reversible Plan Control for Autonomous MySQL Tuning
* URL: https://bugs.mysql.com/bug.php?id=121550
* Abstract: This proposal binds optimizer hints to a statement digest and injects them after parsing, allowing a DBA or tuning system to correct a regressed execution plan without modifying application SQL. The approach is designed to be precise and reversible.
* Short Description of the Feature: This proposal introduces statement outlines that bind optimizer hints to a statement digest and inject them after parsing, allowing DBAs or external tuning systems to correct regressed query plans without changing application SQL. The feature is designed to be precise, reversible, and safe, with component services for digest processing and hint injection, plus a reference component for managing outline rules.


## Category: Extensibility / Ecosystem

### Company: TidesDB
* Title: MySQL Package & Extension Manager
* URL: https://github.com/mysql/mysql-community/issues/144
* Abstract: This proposal explores a package management layer for MySQL extensions so engines, functions, plugins, and components can be installed, versioned, validated, updated, and verified without rebuilding the full MySQL server.
* Short Description of the Feature: A proposal to simplify how MySQL extensions are installed and maintained through a new package management layer. It introduces SQL-based installation and updates, compatibility validation, dependency handling, package verification, and upgrade checks for plugins, storage engines, functions, and components.


### Company: Oracle
* Title: UDT support via extension framework in MySQL - Update
* URL: TBD
* Abstract: This project proposes support for User Defined Types in MySQL, where type implementations can be provided by third-party components. The goal is to allow developers to introduce first-class SQL data types, such as UUIDs or domain-specific identifiers, without requiring every new type to become a built-in server feature.
* Short Description of the Feature: This proposal extends MySQL with support for User Defined Types (UDTs), allowing third-party components to introduce first-class SQL data types such as UUIDs or domain-specific identifiers. Type-specific behavior, including conversion, validation, and operations, would be provided through MySQL’s component framework, making the server’s type system more extensible without requiring every new data type to be implemented as a built-in feature.


### Company: MariaDB
* Title: Marina, the signed plugin catalog for any M-Ecosystem Server: browse verified plugins and components, install them from SQL... and more
* URL: https://github.com/mysql/mysql-community/issues/153
* Abstract: Marina Server provides a signed catalog for MariaDB plugins and MySQL components, allowing extensions to be discovered, verified, installed, upgraded, or removed through SQL. The session will also cover trusted catalogs, private and air-gapped environments, and fleet management.
* Short Description of the Feature: Marina proposes a standardized way to discover and manage MySQL plugins and components, and MariaDB plugins, through signed extension catalogs. It would allow DBAs and developers to verify compatibility and provenance, then install, upgrade, or remove extensions directly from SQL. The proposal also covers trusted catalog signing, compatibility metadata, private and air-gapped deployments, and simpler lifecycle management for third-party extensions.


### Company: VillageSQL
* Title: Open source the full MySQL test suite and QA tooling, not only MTR
* URL: https://github.com/mysql/mysql-community/issues/156
* Abstract: This proposal asks Oracle to open source the additional test suites, harnesses, and QA tools used to qualify MySQL Community Server releases, allowing contributors and downstream distributions to run the same tests and reproduce release results more reliably.
* Short Description of the Feature: This proposal asks Oracle to open source the full MySQL release qualification test suites, harnesses, and QA tooling, not only the public MTR framework. The goal is to let contributors, distributions, and downstream builds run the same tests used for Community Server releases, reproduce results more reliably, and improve the quality of community contributions.


### Company: Tencent
* Title: Typed Value Services for Components: Read, Write, Compare and Hash MySQL Values the Way SQL Does
* URL: https://bugs.mysql.com/bug.php?id=121551
* Related Bug: https://bugs.mysql.com/bug.php?id=121553
* Abstract: Components can currently read and write MySQL values but cannot compare or hash them using the same semantics as SQL. This proposal introduces typed value services for SQL type families so component operations can behave consistently with the MySQL server.
* Short Description of the Feature: This proposal extends MySQL component value services so components can process SQL values using the same semantics as the server. It adds typed read/write, compare, and hash support for strings, JSON, DECIMAL, and temporal values, enabling component-based operations such as grouping, joins, sorting, and deduplication to behave consistently with MySQL SQL semantics.


### Company: Tencent
* Title: Pluggable Table Functions, Part 2: Streaming Rows, Rescan Safety and Row Estimates for Component Table Functions
* URL: https://bugs.mysql.com/bug.php?id=121553
* Related Bug: https://bugs.mysql.com/bug.php?id=120978
* Abstract: This follow-up proposal extends pluggable component table functions with a streaming open/next/close interface, rescan-safety handling, and component-provided optimizer row estimates. The goal is to avoid unnecessary full materialization and improve execution and optimizer behavior.
* Short Description of the Feature: This proposal extends pluggable component table functions with streaming row execution, rescan-safety handling, and optimizer row estimates. It allows components to produce rows on demand through an open/next/close interface, avoid unnecessary full materialization, stop work early for LIMIT, and provide the optimizer with more accurate cardinality information.


## Category: Performance & Observability

### Company: Oracle
* Title: Cascading Read Replicas for InnoDB Cluster
* URL: https://github.com/mysql/mysql-community/issues/149
* Abstract: Cascading Read Replicas could increase read capacity while reducing WAN traffic and replication load on InnoDB Cluster members. The session will discuss proposed support through MySQL Shell's AdminAPI and MySQL Router, including health, lag, routing, and upstream failure considerations.
* Short Description of the Feature: This proposal would allow a managed Read Replica to replicate from another Read Replica within an InnoDB Cluster topology. The goal is to increase read capacity while reducing WAN traffic and replication load on Cluster members, with MySQL Shell’s AdminAPI and MySQL Router providing topology management, health monitoring, lag visibility, and routing support.


### Company: Oracle
* Title: Modernising MySQL CDC: Readable Changes and Native Parallel Replay
* URL: https://bugs.mysql.com/bug.php?id=121530
* Abstract: This session explores extending mysqlbinlog to expose MySQL binary log changes in a readable, lossless format that applications can consume while retaining the information required for native replay. It also explores integration with MySQL's Change Stream Applier for parallel replay.
* Short Description of the Feature: A proposal to expose MySQL binary log changes in a structured, application-readable format that can also be replayed natively through MySQL’s replication applier. The feature would preserve transaction boundaries, GTID identity, schema changes, and native row-application semantics while simplifying CDC consumption and replay workflows.


### Company: Percona
* Title: Optimization for InnoDB buffer pool LRU mutex contention
* URL: https://github.com/mysql/mysql-community/issues/155
* Pull Request: https://github.com/mysql/mysql-server/pull/859
* Bug: https://bugs.mysql.com/bug.php?id=121532
* Abstract: This session covers two InnoDB changes aimed at reducing buffer pool LRU contention in I/O-bound workloads: narrowing the scope of the LRU mutex during page reads and correcting an iterator issue that caused repeated rescanning.
* Short Description of the Feature: This proposal optimizes InnoDB buffer pool LRU handling to reduce mutex contention and unnecessary repeated scanning during I/O-bound workloads. It narrows the scope of the LRU_list_mutex so page reads can proceed more concurrently and fixes an LRU iterator bug that caused repeated rescanning, improving throughput and scalability under high concurrency.


### Company: Alibaba
* Title: Optimizing Replication Lag for Large Transactions and DDL
* URL: https://github.com/mysql/mysql-community/issues/115
* Abstract: This session explores Binlog Real-Time Replication, which streams events from long-running transactions and DDL operations while they are still executing and applies them concurrently on replicas. The goal is to reduce replication lag and improve semi-synchronous replication stability.
* Short Description of the Feature: This proposal introduces Binlog Real-Time Replication (BRR), which streams binlog events for large uncommitted transactions and DDL operations to replicas so they can be applied concurrently before the source transaction completes. The goal is to significantly reduce replication lag and prevent large transactions from causing semi-synchronous replication stalls or timeouts.


### Company: Alibaba
* Title: Parallel InnoDB Redo Recovery
* URL: https://github.com/mysql/mysql-community/issues/157
* Abstract: This session explores parallel InnoDB crash recovery by parsing redo log chunks concurrently, preserving required ordering through an ordered merge stage, and applying independent page changes using a dynamically scheduled worker pool.
* Short Description of the Feature: This proposal adds optional parallel InnoDB redo recovery to reduce crash-recovery time by parsing redo log chunks concurrently, merging them in log order, and applying independent page changes in parallel. The design preserves existing recovery correctness and on-disk formats while allowing systems with available CPU and memory to recover faster.


### Company: Contributor
* Title: Restoring NUMA Performance scale, and improvement
* URL: https://github.com/buildup-db/mysql-server-RP
* Abstract: This session discusses work to restore and further improve MySQL performance scaling on NUMA systems, addressing regressions observed between earlier MySQL versions and applying additional optimizations based on previous research.
* Short Description of the Feature: A proposal to improve MySQL performance scaling on NUMA systems by addressing regressions observed since MySQL 8.0 and applying further optimizations in MySQL 8.4. The work focuses on improving scalability as CPU core counts increase across NUMA nodes.
* Note: A specific related MySQL Bug, GitHub Issue, or Pull Request has not yet been provided.


### Company: Oracle
* Title: MySQL Health Monitor - Progress Update
* URL: https://github.com/mysql/mysql-community/issues/34
* Abstract: This brief update covers what was delivered for MySQL 26.10.0 and outlines plans for MySQL 27.1.0 in January 2027.
* Short Description of the Feature: This feature provides a built-in MySQL Health Monitor for on-premises deployments, exposing key system health information such as disk usage, memory pressure, CPU activity, process activity, and resource trends through Performance Schema. It also provides warnings for critical resource conditions to help DBAs detect and address operational issues before they impact server stability.

