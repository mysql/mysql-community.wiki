## MySQL Contributor Summit, Aug 5-6, 2026 ‐ Proposed Agenda

- **Location:** Oracle Broomfield, 500 Eldorado Blvd., Broomfield, CO 80021
- **Room:** 2103
- **Time zone:** Denver local time, MDT (UTC−6)

### Day 1, Aug 5, 2026

| MDT Time | UTC Time | Duration | Session / Proposal Title | Speaker(s) | Roadmap Category | Link |
|---|---|---|---|---|---|---|
| **8:30-9:00 AM** | 14:30-15:00 UTC | 30mins | Breakfast & Networking |  |  |  |
| **9:00-9:30 AM** | 15:00-15:30 UTC | 30mins | Welcome & Summit Overview + Demo | Heather VanCura | N/A - Community / Governance |  |
| **9:30-10:00 AM** | 15:30-16:00 UTC | 30mins | Native VECTOR Store and VECTOR INDEX Support for MySQL<br>Vector Index in CloudSQL MySQL | Mayank Prasad (Oracle)<br>Inaam Rana (Google) | AI & Cloud | [MySQL Bug #120425](https://bugs.mysql.com/bug.php?id=120425)<br>[GitHub Issue #3](https://github.com/mysql/mysql-community/issues/3) |
| **10:00-10:15 AM** | 16:00-16:15 UTC | 15mins | Design Review: AI / Vector Proposals | All | AI & Cloud |  |
| **10:15-10:30 AM** | 16:15-16:30 UTC | 15mins | Supporting Unicode 17 and Future Unicode Versions in MySQL | Ryusuke Kajiyama (Oracle) | Developer / DBA Experience | [MySQL Bug #120486](https://bugs.mysql.com/bug.php?id=120486)<br>[GitHub Issue #75](https://github.com/mysql/mysql-community/issues/75) |
| **10:30-10:45 AM** | 16:30-16:45 UTC | 15mins | Design Review: Developer / DBA Experience and Documentation | All | Developer / DBA Experience |  |
| **10:45-11:00 AM** | 16:45-17:00 UTC | 15mins | Coffee Break |  |  |  |
| **11:00-11:15 AM** | 17:00-17:15 UTC | 15mins | Built-in MySQL Health Monitor for On-Premises Deployments | Christopher Powers (Oracle) | Performance & Observability | [MySQL Bug #120447](https://bugs.mysql.com/bug.php?id=120447)<br>[GitHub Issue #34](https://github.com/mysql/mysql-community/issues/34) |
| **11:15-11:30 AM** | 17:15-17:30 UTC | 15mins | IBD File Offline Examiner / Lunette: InnoDB Files Viewer | Jakub Łopuszański (Oracle) | Performance & Observability |  [GitHub Issue #93](https://github.com/mysql/mysql-community/issues/93) |
| **11:30-11:45 AM** | 17:30-17:45 UTC | 15mins | InnoDB B+Tree Performance Optimization: Insert Path Improvements and Concurrent Split Handling | Oracle (TBD) | Performance & Observability | [MySQL Bug #120434](https://bugs.mysql.com/bug.php?id=120434)<br>[GitHub Issue #28](https://github.com/mysql/mysql-community/issues/28) |
| **11:45-12:00 PM** | 17:45-18:00 UTC | 15mins | InnoDB Recovery Improvements | Inaam Rana (Google) | Performance & Observability | [MySQL Bug #106768](https://bugs.mysql.com/bug.php?id=106768)<br>[GitHub Discussion #91](https://github.com/orgs/mysql/discussions/91) |
| **12:00-12:15 PM** | 18:00-18:15 UTC | 15mins | Make InnoDB Bulk Load Available in MySQL Community Edition | Annamalai Gurusami & Niksa Skeledzija (Oracle) | Performance & Observability | [GitHub Issue #94](https://github.com/mysql/mysql-community/issues/94) |
| **12:15-12:30 PM** | 18:15-18:30 UTC | 15mins | Design Review: Performance: InnoDB, Recovery, and Bulk Load Proposals | All | Performance & Observability |  |
| **12:30-12:45 PM** | 18:30-18:45 UTC | 15mins | Short Break |  |  |  |
| **12:45-1:05 PM** | 18:45-19:05 UTC | 20mins | Optimized Binlog Handling of Large Transactions: Constant-Time Binlog | Omar Farhat (AWS) | Performance & Observability | [GitHub Issue #683](https://github.com/mysql/mysql-server/issues/683) |
| **1:05-1:20 PM** | 19:05-19:20 UTC | 15mins | In-Memory Relaylog for Replication: Improved Replication Performance | Omar Farhat (AWS) | Performance & Observability | [GitHub Issue #684](https://github.com/mysql/mysql-server/issues/684) |
| **1:20-2:00 PM** | 19:20-20:00 UTC | 40mins | Design Review: Performance part 2: Binlog, Replication, and Bulk Load Proposals | All | Performance & Observability |  |
| **2:00-3:00 PM** | 20:00-21:00 UTC | 1hr | Lunch |  |  |  |
| **3:00 PM** | 21:00 UTC |  | End of Day 1 |  |  |  |

### Day 2, Aug 6, 2026

| MDT Time | UTC Time | Duration | Session / Proposal Title | Speaker(s) | Roadmap Category | Link |
|---|---|---|---|---|---|---|
| **8:30-9:00 AM** | 14:30-15:00 UTC | 30mins | Breakfast & Networking |  |  |  |
| **9:00-9:15 AM** | 15:00-15:15 UTC | 15mins | Day 1 Recap | Heather VanCura | N/A - Community / Governance |  |
| **9:15-9:30 AM** | 15:15-15:30 UTC | 15mins | Binlog Commit Optimization for Large Transactions and NET::buff Memory Optimization | Libing Song (Alibaba) | Performance & Observability | [GitHub Issue #78](https://github.com/mysql/mysql-community/issues/78)<br>[MySQL Bug #108912](https://bugs.mysql.com/bug.php?id=108912)<br> [GitHub Issue #77](https://github.com/mysql/mysql-community/issues/77)<br>[MySQL Bug #24](https://github.com/mysql/mysql-community/issues/24) |
| **9:30-9:45 AM** | 15:30-15:45 UTC | 15mins | Design Review: Performance part 3: Replication and Binlog Proposals | All | Performance & Observability |  |
| **9:45-10:00 AM** | 15:45-16:00 UTC | 15mins | MySQL User Defined Type Project | Marc Alff (Oracle) | Extensibility / Ecosystem | [GitHub Issue #674](https://github.com/mysql/mysql-server/issues/674) |
| **10:00-10:15 AM** | 16:00-16:15 UTC | 15mins | Design Review: Extensibility | All | Extensibility / Ecosystem | | 
| **10:15-10:30 AM** | 16:15-16:30 UTC | 15mins | Pluggable Table Functions: A Component Service for User-Defined Set-Returning Functions in MySQL | Kaiwang Chen (Tencent) | Extensibility / Ecosystem | [MySQL Bug #120978](https://bugs.mysql.com/bug.php?id=120978)<br>[GitHub Issue #92](https://github.com/mysql/mysql-community/issues/92) |
| **10:30-10:45 AM** | 16:30-16:45 UTC | 15mins | TidesDB as a MySQL Storage Engine | Alex Padula (TidesDB) | Extensibility / Ecosystem | [GitHub Issue #82](https://github.com/mysql/mysql-community/issues/82) |
| **10:45-11:00 AM** | 16:45-17:00 UTC | 15mins | Support DuckDB as a Columnar Storage Engine in MySQL | Zongzhi Chen (Alibaba) | Extensibility / Ecosystem | [GitHub Issue #76](https://github.com/mysql/mysql-community/issues/76) |
| **11:00-11:15 AM** | 17:00-17:15 UTC | 15mins | Design Review: Extensibility and Storage Engine Discussion | All | Extensibility / Ecosystem |  |
| **11:15-11:30 AM** | 17:15-17:30 UTC | 15mins | Relicense the MySQL Reference Manual under a Free License | Dominic Preuss & Kat Cosgrove (VillageSQL) | Developer / DBA Experience | [GitHub Issue #74](https://github.com/mysql/mysql-community/issues/74) |
| **11:30-11:45 AM** | 17:30-17:45 UTC | 15mins | Coffee Break |  |  |  |
| **11:45 AM-1:00 PM** | 17:45-19:00 UTC | 1 hr 15 mins | Community & Governance Update | Heather VanCura / Lilly Berry / Scott Stroz / Henrik Ingo | N/A - Community / Governance |  [Slides](https://github.com/user-attachments/files/30909949/August_MySQL_Contributor_Summit_Community.pdf) |
| **1:00-1:30 PM** | 19:00-19:30 UTC | 30mins | Summit Wrap-up and any action items/open questions | Heather VanCura | N/A - Community / Governance |  |
| **1:30-2:30 PM** | 19:30-20:30 UTC | 1hr | Lunch |  |  |  |
| **2:30 PM** | 20:30 UTC |  | End of Summit |  |  |  |
