# Contributor Summit Agenda - Wiki-ready Markdown


## Room 102 Draft Agenda - 15-minute proposal slots

| Time | Room | Session / Proposal Title | Speaker(s) | Roadmap Category | Notes |
|---|---:|---|---|---|---|
| 8:00AM-9:00AM | 102 | Breakfast/Coffee |  | Fixed agenda item |  |
| 9:00AM-9:15AM | 102 | Opening Session | Jason / Heather / Gopal | Fixed agenda item |  |
| 9:15AM-9:30AM | 102 | MyVector: Component Architecture Migration for MySQL 8.4 LTS and 9.7 LTS | Alkin Tezuysal (ACE/RS) | Extensibility / Ecosystem / Tooling | Extension/component architecture + vector ecosystem |
| 9:30AM-9:45AM | 102 | Native VECTOR Store and VECTOR INDEX Support for MySQL | Mayank Prasad (Oracle) | AI & Cloud | Strong direct AI/Cloud fit; vector index/search roadmap |
| 9:45AM-10:00AM | 102 | Official MySQL-Native MCP Interface for AI Assistants and LLM Tools | Miroslav Rajcic (Oracle) | AI & Cloud | AI assistant / LLM tooling fit |
| 10:00AM-10:15AM | 102 | Performance Improvements and Vector Support | Abhinav Dhandh / Jignesh Shah (Amazon) | Performance & Observability (AI & Cloud) | Mixed P&O + AI topic; placed here to use the open AI/Cloud 10-minute slot |
| 10:15AM-10:30AM | 102 | Discussion |  | AI & Cloud | Side rooms for follow-up discussion on AI & Cloud topics |
| 10:30AM-10:45AM | 102 | InnoDB B+Tree Performance Optimization, Part 1: Insert Path Improvements and Concurrent Split Handling | Zhao Song (Contributor) | Performance & Observability | Direct performance optimization topic |
| 10:45AM-11:00AM | 102 | Improving Hypergraph Optimizer Performance and Feature Parity | Øystein Grøvlen (Oracle) | Performance & Observability | Optimizer performance topic; fits P&O block well |
| 11:00AM-11:15AM | 102 | Structured JSON Optimizer Trace for the Hypergraph Optimizer | Øystein Grøvlen (Oracle) | Performance & Observability | Optimizer diagnostics / observability topic |
| 11:15AM-11:45 | 102 | Discussion |  | Performance & Observability | Side rooms for follow-up discussion on Performance & Observability topics |
| 11:45AM-12:15PM |  | Break |  | Fixed agenda item |  |
| 12:15PM-12:30PM | 102 | System-versioned tables for MySQL (SQL:2011 temporal tables) | Vinicius Grippa&Tanmay Sinha (Readyset) | Developer / DBA Experience | Developer experience with observability touchpoint |
| 12:30PM-12:45PM | 102 | Native Support for BOOLEAN, UUID, and SQL ARRAY Data Types in MySQL | Øystein Grøvlen (Oracle)<br>(Roy Lyseng (Oracle)) | Developer / DBA Experience | SQL standards / developer usability |
| 12:45 PM-1:00PM | 102 | Provide a better way for chunking a dump of tables with composite primary key in mydumper/mysqlshell | Sveta Smirnova/ Kamil Holubicki (Percona) | Developer / DBA Experience | Composite PK dump chunking cluster - keep together in Topics for Review; decide whether to merge, choose one, or move to breakout. |
|  |  | Improve mysqlsh util.dumpInstance() chunking for composite PRIMARY KEY tables |  | Composite PK dump chunking | Composite PK dump chunking cluster - keep together in Topics for Review; decide whether to merge, choose one, or move to breakout. |
| 1:00PM-1:15PM | 102 | DB Modeling for MySQL Workbench 10 | Workbench team (Oracle) | Developer / DBA Experience |  |
| 1:15PM-1:30PM | 102 | Native DATETIME WITH TIME ZONE Support in MySQL | Roy Lyseng (Oracle) | Developer / DBA Experience | SQL standards / temporal type usability |
| 1:30PM-2:00PM | 102 | Discussion |  | Developer / DBA Experience |  |
| 2:00PM-3:00PM |  | Lunch |  | Fixed agenda item |  |

## Breakout Room 1 (104) Draft Agenda

| Time | Room | Session / Proposal Title | Speaker(s) | Roadmap Category | Notes |
|---|---:|---|---|---|---|
| 3:00PM-3:15PM | 104 | Toward a Stable, Versioned Extension API and ABI for MySQL | Dominic Preuss / Adam Levin (VillageSQL) | Extensibility / Ecosystem / Tooling | Core extensibility proposal |
| 3:15PM-3:30PM | 104 | TBD |  |  |  |
| 3:30PM-3:45PM | 104 | Support InnoDB-based binary log (transactional binlog stored within InnoDB) | Vinicius Grippa&Tanmay Sinha (Readyset) | Extensibility / Ecosystem / Tooling / Performance | Mixed P&O + ecosystem/tooling topic; placed here due backup/replication tooling angle |
| 3:45PM-4:00 PM | 104 | Extensions Framework | Amazon | Extensibility / Ecosystem / Tooling |  |
| 4:00PM-4:15PM | 104 | MySQL network protocols | Daniël van Eeden (Contributor) | Extensibility / Ecosystem / Tooling | Ecosystem/connectors topic, community-facing |
| 4:15PM-5:00PM | 104 | Discussion |  | Extensibility / Ecosystem / Tooling | Side rooms for follow-up discussion on Extensibility / Ecosystem / Tooling topics |
| 5:00PM-5:30PM |  | Break |  | Fixed agenda item |  |

## Breakout Room 2 (106) Draft Agenda

| Time | Room | Session / Proposal Title | Speaker(s) | Roadmap Category | Notes |
|---|---:|---|---|---|---|

## PlanetMySQL, Ecosystem, Outreach, Bugs/Contribution Process, Releases, Governance, Metrics

| Time | Room | Session / Proposal Title | Speaker(s) | Roadmap Category | Notes |
|---|---:|---|---|---|---|
| 3:00PM-3:15PM | 106 | Governance including bugs and contribution process | Heather VanCura |  |  |
| 3:15PM-3:30PM | 106 | Product Management Session - Release Versioning, Numbering, LTS, | Mike Frank, Jayant Sharma |  |  |
| 3:30PM-3:45PM | 106 | Planet MySQL Updates and Expansion | Scott Stroz |  |  |
| 3:45PM-4:00PM | 106 | Community Outreach, events, MUGs, MySQL in Education | Heather VanCura |  |  |
| 4:15PM-4:30PM | 106 | Contributor License Discussion | Jim Wright/Adam Levin (VillageSQL) |  |  |
| 4:30PM-5:00PM | 106 | Discussion |  |  |  |
| 5:00PM-5:30PM |  | Break |  | Fixed agenda item |  |

## Room 102 Draft Agenda - 15-minute proposal slots

| Time | Room | Session / Proposal Title | Speaker(s) | Roadmap Category | Notes |
|---|---:|---|---|---|---|
| 3:00PM-3:15PM | 102 | Controlled Deletion of Obsolete UUIDs from GTID State | Nuno Carvalho (Oracle) | Performance & Observability | Operational/replication bug-management fit |
| 3:15PM-3:30PM | 102 | Partition Pruning Visibility in Iterator-Based EXPLAIN Output | Kajori Banerjee (Oracle) | Performance & Observability | Strong observability/query diagnostics fit |
| 3:30PM-3:45PM | 102 | Built-in MySQL Health Monitor for On-Premises Deployments | Christopher Powers (Oracle) | Performance & Observability | Strong observability/operations fit |
| 3:45PM-4:00 PM | 102 | DDL Triggers for Schema Change Auditing and Control in MySQL | Praveenkumar Hulakund (Oracle) | Governance / operations | Governance/operations topic - good discussion or backup candidate if time opens. |
| 4:00PM-4:15PM | 102 | InnoDB Batch Commit Support for Optimized Group Commit and Replication Apply | Nuno Carvalho (Oracle) | Replication performance/scalability | Replication performance/scalability cluster - strong candidate for breakout, backup slot, or merged discussion. |
| 4:15PM-4:30PM | 102 | Next-Generation MySQL Replication Performance and Scalability Improvements | Karolina Szczepankiewicz (Oracle) | Replication performance/scalability | Replication performance/scalability cluster - strong candidate for breakout, backup slot, or merged discussion. |
| 4:30PM-5:00PM | 102 | Discussion |  |  |  |
| 5:00PM-5:30PM | tbd | Break/Presentation on Performance Benchmark to close the day | Yasufumi | Performance Benchamarks |  |
| 5:30PM | 102 | Closing |  | Fixed agenda item |  |