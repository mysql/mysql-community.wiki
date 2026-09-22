> Note: This document describes in detail a new process for writing design documentation for new features in mysql-server. It has been extensively reviewed within senior MySQL engineering and is authoritative immediately upon publication. (September 1, 2026) Note that this obsoletes most of the previous guidance for proposing new features, in particular: While you'd still create a github issue for project management and tracking purposes, the issue is no longer the place to write and review the entire design, nor do you attach a pdf or markdown file to it. Instead the majority of your proposal is now a markdown file in the mysql-server repo itself, under a new directory `design/`. Said file is still the good old _worklog format_ that we've used since forever. It is just the tooling and process that is changing, not the content.
>
> This file itself will also live inside the mysql-server repository, and its canonical URL will be [https://github.com/mysql/mysql-server/tree/trunk/Docs/contributing/design-and-implementation-pull-request.md](https://github.com/mysql/mysql-server/tree/trunk/Docs/contributing/design-and-implementation-pull-request.md). 
>
> The mysql-community wiki is used as an interim location while we wait for this file to appear in the public mysql-server repo.

------
[Contributing to MySQL](https://dev.mysql.com/community/contributing/) | [mysql-server CONTRIBUTING.md](https://github.com/mysql/mysql-server/blob/trunk/CONTRIBUTING.md)

------

# Proposal Design and Implementation using a single Pull Request

As MySQL development moves to GitHub, design specifications should be reviewed through pull requests alongside the source code. This proposal introduces a top-level `design/` directory in the MySQL server repository, containing design specifications as Markdown files.

This makes design review visible, traceable, and integrated with the normal development workflow. Approved specifications become part of the repository history and remain available to developers maintaining the implementation later.

Once implemented and delivered, a design specification is a historical record and must not be modified to describe subsequent changes. Later work must use a new Issue and, where a design specification is required, a new specification that references the earlier work


## Repository structure

The repository will contain a top-level design/ directory organized by module. The module structure should follow the existing WorkLog queue/module organization where practical.

```text
design/
├── README.md                 # How the design-review process works
├── TEMPLATE.md               # Template for new design specifications
├── binary-log/
├── innodb/
├── optimizer/
├── parser/
├── replication/
├── runtime/
├── security/
└── server/
```
The README.md file defines the process, including review expectations, ownership, filename conventions, the relationship between design and implementation review, and conventions for linking Issues and pull requests.

Each design specification must be stored as a Markdown file in the relevant module directory.
The filename must contain the number of the primary GitHub Issue followed by a short description:

`design/<module>/<issue-number>-<short-description>.md`

For example:

```text
design/optimizer/12345-hash-join-spill-to-disk.md
design/innodb/23456-online-ddl-improvements.md
```

If the Markdown file refers to additional files, these files must be placed in a subdirectory with the same name (excluding the `.md` suffix:

```text
# Small design
design/optimizer/12345-hash-join-spill-to-disk.md

# Optional supplementary artifacts for a small design
design/optimizer/12345-hash-join-spill-to-disk/
  diagram.svg
  benchmark-results.md

# Larger design
design/optimizer/12345-hash-join-spill-to-disk.md
design/optimizer/12345-hash-join-spill-to-disk/
  requirements.md
  high-level-design.md
  low-level-design.md
  diagram.svg
```

If a design covers several GitHub Issues, one should be identified as the primary tracking Issue and used in the filename. All related Issues must be listed in the specification.

## Design-review workflow

1. One or more GitHub Issues are created for the feature or project.
2. The designer creates a branch containing the initial design specification under `design/<module>/`.
3. The designer opens a pull request and requests review from the relevant design reviewers.
4. The pull-request description links to the corresponding Issues and design specification:

```text
## Tracking

- Primary issue: #12345
- Related issues: #12346, #12347
- Design: design/optimizer/12345-hash-join-spill-to-disk.md
```

5. The author adds a reference to the design-review pull request in each corresponding GitHub Issue:

```text
Design review: #67890
```

6. Design discussion takes place directly in the pull request. Revisions to the design specification are made as commits on the branch.
7. Implementation may take place on the same branch and in the same pull request. It is not necessary to wait for design approval before starting implementation.
8. Before the pull request is merged, both the design and the implementation must be approved. Design and implementation may be reviewed and approved by different people.
9. Changes discovered during implementation should be reflected in the design specification before the implementation is merged. The merged specification should accurately describe the implementation delivered by the pull request or project.
10. The pull-request description should use an issue-closing keyword only for Issues that are fully resolved by the merge:

```text
Fixes #12345
```

Issues that are related but not completed must be referenced without an issue-closing keyword.

GitHub closes linked Issues when a pull request using a supported closing keyword is merged into the default branch. See [GitHub’s documentation on linking pull requests and Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

Note that early feature proposals do not require a design pull request. They may be discussed and tracked in a GitHub Issue. Once a proposal has reached the point where a design specification is to be reviewed, it must have both a GitHub Issue and a design pull request. The Issue provides tracking and discussion; the pull request reviews and merges the specification.

## Separate design and implementation pull requests

For modest and well-bounded changes, the design specification and implementation may be developed and reviewed in the same pull request.

A separately merged specification is an exception to the normal combined workflow. It is appropriate for large, risky, cross-module, or long-running projects, and for umbrella specifications that describe an overall design whose implementation is intentionally divided among several related Issues and pull requests.

A separate workflow may look like this:

```text
GitHub Issues
      │
      ▼
Design pull request with Status: Draft
      │
      ▼
Approved design merged with Status: Accepted
      │
      ├──────────────┬──────────────┐
      ▼              ▼              ▼
Implementation PR  Implementation PR  Implementation PR
      └──────────────┴──────────────┘
                     │
                     ▼
       Final design updated Status: Implemented
```

In this workflow:

* The design-only pull request should use neutral references such as `Related to #12345`; it should not close the implementation Issues.
* The merged design specification must contain `Status: Accepted` immediately after its Issue references.
* Each implementation pull request should reference the relevant Issues and the merged design specification.
* Each corresponding Issue should reference both the design-review pull request and the relevant implementation pull requests.
* A project may cover several Issues and may be delivered through several implementation pull requests.
* Implementation-driven changes to the design should be committed to the design specification as part of the implementation pull requests.
* `Status: Accepted` should remain until the planned implementation has been completed. The final implementation pull request should change it to `Status: Implemented`.
* Only Issues completed by a particular implementation pull request should be closed by that pull request.

## Design and implementation approval

Design approval and implementation approval are separate responsibilities, even when both are performed in the same pull request.

A pull request may contain code before the design is approved. However, it must not be merged until:

* The design has been approved by the relevant design reviewers.
* The implementation has been approved by the relevant code reviewers.
* Material differences between the approved design and implementation have been reflected in the specification.
* The updated specification has received any necessary renewed design approval.

The repository process should make it possible to determine which approval applies to the design and which applies to the implementation. This may be done through requested reviewer roles, labels, review comments, or another lightweight convention defined in `design/README.md`.

## Ownership and reviewers

Each module directory under `design/` will have designated owners. These owners should be configured through the repository’s `CODEOWNERS` file so that relevant reviewers are requested automatically.

The following rules should apply:

* A design requires approval from the owners of the affected module.
* A cross-module design requires reviewers from each materially affected module.
* Additional specialist reviewers should be requested when the design has significant implications for areas such as security, replication, upgrade behavior, persisted data, performance, or observability.
* The author of a design cannot provide its required design approval.
* Implementation approval follows the ownership rules for the affected source code and may be provided by different reviewers.

`design/README.md` should document how required reviewers are determined and how design approval is recorded.

## Responsibilities of the Issue and design specification

The GitHub Issue and design specification have different purposes and should not duplicate each other unnecessarily. 

The GitHub Issue is the tracking and discussion vehicle for the work. It may contain a short summary of the problem, motivation, intended outcome, scope, and acceptance criteria, and it must link to the design specification and the relevant pull requests.

The design specification is the authoritative record of the work. It should contain the detailed problem statement and motivation where needed to understand the design, together with the precise functional and non-functional requirements, proposed architecture, alternatives, and validation plan.

Requirements may be summarized in the Issue, but their detailed and normative form should reside in the design specification. Information that evolves during design and implementation should have one authoritative location and be linked from the other location rather than copied.

Requirements in a design specification describe the current work item—new or changed behavior and its constraints. The collection of specifications is not intended to be a complete product-requirements database.

## Linking conventions

The relationship between Issues, design specifications, and pull requests should be bidirectional.
A pull request should contain a tracking section such as:

```
## Tracking

- Primary issue: #12345
- Related issues: #12346, #12347
- Design: `design/optimizer/12345-hash-join-spill-to-disk.md`
```

Each related Issue should contain links to the applicable pull requests:

```
Design review: #67890
Implementation: #67910, #67911
```

When references cross repository boundaries, the fully qualified form must be used:

```
mysql/mysql-server#12345
```

Closing keywords such as `Fixes`, `Closes`, and `Resolves` should be reserved for implementation pull requests that complete the referenced Issue. Design-only pull requests and partial implementation pull requests should use neutral references.

## Lifecycle  of a design specification

A design specification records the design for a particular feature or project.

The specification should be updated during implementation so that it accurately describes what is delivered. This applies whether the implementation is in the same pull request or is divided across several pull requests.

Once the implementation has been completed and merged, the specification should be treated as a historical record and should not normally be updated to describe later changes.

A later task that changes the design should create its own Issue and, when appropriate, its own design specification. The new specification should reference the earlier design and explain which parts are being extended or changed. The earlier specification remains an accurate description of the work for which it was created.

A design merged before its implementation should contain:

```text
Status: Accepted
```

The final implementation pull request must remove this line after the specification has been updated to reflect the completed implementation. No other lifecycle status is required.

## Benefits

* Design discussions and decisions are recorded with the code.
* Reviewers can compare the implementation directly with the agreed design.
* Specifications are versioned, searchable, and retained with the source code.
* Future maintainers can find the rationale for significant changes without relying on a separate system.
* The process uses the same pull-request tools and review practices as implementation work.
* Issues, specifications, and pull requests have explicit bidirectional links.
* Design and implementation can be approved by the people best qualified to review each.
* A single design can support multiple Issues and implementation pull requests.
* The merged specification reflects the implementation delivered by the project.

Appendix: `design/_TEMPLATE.md`

```markdown
# Structure and Organization
- The specification MUST have four sections:
    1. High Level Design
    2. Requirements
    3. High Level Specification
    4. Low Level Design- Such sections are described below.- They must always exist in the specification.
# Language
- Text must be clear, blunt and without ambiguity.- Follow RFC2119 guidelines for wording when expressing requirements.
    - Considering that using SHALL may be interpreted as referring to future tense:
        - Do not use SHALL, use MUST instead.
        - Do not use SHALL NOT, use MUST NOT instead.- Do not introduce technical acronyms before defining them.
    - For example, prior to using the acronym 'MHS', introduce it as 'MySQL Heatwave Service (MHS)'.
# Sections

This section introduces details about each section listed on previously.
## High Level Design
- This section must always exist.
- High Level Design is typically referred to as HLD.
- An HLD is a broad description of what the specification is about.
- The following sub-sections sections form the structure for the HLD section of the specification.
    - Executive Summary
    - Motivation and User Stories
    - Scope
    - Related Work
    - References
### Executive Summary
- This sub-section must always exist.
- Must contain a couple of sentences stating what this worklog implements and what the benefit to the user is.
- The reader must understand what the specification is about just by reading these two sentences.
- Do not write more than 3 sentences
.- Only use a single paragraph.
### Motivation and User Stories
- This sub-section must always exist.
- Must contain at most 2 short paragraphs explaining why is the feature important and needed for our users.
- Must contain a list of the user stories that further detail the motivation. User stories highlight not only the actors involved and what functionality they want but also what goal are they trying to achieve with the feature
- User stories are written using the following format:
    - As a <actor description> I want to <describe functionality the actor wants implemented> so that I <describe the ultimate goal that the actor wants to accomplish>
### Scope
- This sub-section must always exist.
- Must describe the overall scope of the specification by stating in global terms what components are going to be 
  extended and modified. Also state which are not part of this specification.
    - For example, an extension in the MySQL server functionality may require also extensions in the tools and connectors, but this specification does not cover those.
### Related Work
- This sub-section is optional.- If there is other work that relates to the specification, reference it here and 
  explain how it relates.
### References
- This sub-section is optional.
- List links and URLs to important and relevant documents, projects, or specifications that may be deemed 
  interesting to the one writing, implementing, testing and documenting this specification.
## Requirements
- This section must always exist.
- It is composed of two sub-sections:
  - functional requirements
  - non-functional requirements- Each sub-section must list very clearly, and very bluntly, functional and non-functional requirements. Collectively these must observe the user stories listed in the HLD section.- Requirements must use the words as specified in RFC2119.
    - "MUST", "MUST NOT", "REQUIRED", "NOT REQUIRED" to define what that system will and will not do.
    - "MAY", "MAY NOT", to define what is not required that the system to do but it may do under certain circumstances.
    - "OPTIONAL", "NOT REQUIRED", to define what is optional and therefore the system may or may not implement it.
### Functional Requirements
- This sub-section must always exist.
- Functional requirements must specify the functionality added or removed. 
  They capture the new behavior and how the user can engage it via the user interface.
- Functional requirements must include error specifications, new commands, new system interfaces.
### Non-functional Requirements
- This sub-section must always exist.
- Non-functional requirements do not describe or impose functionality restrictions or behavior.
- Non-functional requirements describe behavior variations not functional behavior.
- Example: list quantifiable statements related to performance variations, such as the effects of the implementation of the feature in terms of transaction execution latency or the overall system throughput.
    - The implementation must not decrease throughput in terms of transactions per second, when compared with the baseline under the same benchmark.
    - Example: list quantifiable statements expressing the limit of how much more memory by each session or even the MySQL server will be used once this feature is implemented.
    - The implementation must not increase memory usage average more than 5% when compared to the baseline under the same benchmark.
## High Level Specification
- This section must always exist.
- The high level specification is also referred to as HLS for short.
- The following sections must exist in the HLS part of the specification:
    - Technical Summary
        - Alternatives Considered
    - User Interface
        - Controls
        - Observability
        - Usage
    - Security Context
    - System Resources
    - Deployment and Installation
    - Protocols
    - Failure Model
    - Upgrade/Downgrade
    - Cross-version Replication
### Technical Summary
- This sub-section must always exist
- Must provide additional technical context and summarizes the specification
- Must show the reader the overall idea of the specification
- May include a block diagram and the relationship between the different parts
- If there are alternatives considered, must refer them in a sub-sub-section named "Alternatives Considered"
    - If other alternatives exist, must explain why the approach was selected over the alternatives.
#### Alternatives Considered
- This sub-sub-section is optional.- Must contain considerations of alternative approaches and the reason they were not selected.
### User Interface
#### Controls
- This section must always exist.- In case there are no changes in this area, just write: "Not applicable"- If there are interface changes allowing the user to control the feature, this sub-section must describe those changes.- The list of interface changes that allow users to control the feature must include:
    - added or removed SQL statements that allow the user to control behavior of the feature.
        - Examples of control statements:
            - ALTER INSTANCE RELOAD TLS
            - ALTER INSTANCE DISABLE INNODB REDOLOG
    - added or removed system variables
    - added or removed command line options
    - added or removed parameter to CHANGE REPLICATION SOURCE TO, START REPLICA, STOP REPLICA, START GROUP_REPLICATION or STOP GROUP_REPLICATION.
- If a new system variable is introduced, the specification must contain the following:
    - NAME: <name of the option>
    - VALUES: <allowed values>
    - DEFAULT: <default value>
    - SCOPE: GLOBAL|SESSION
    - REPLICATED: Yes/No
    - DYNAMIC: Yes/No
        - Every system variable must be dynamic. If you want to introduce a non-dynamic variable you must thoroughly motivate it
    - PERSIST: PERSIST, PERSIST_ONLY, NOT PERSISTABLE
    - PRIVILEGES: <list of privileges>
        - the privileges required to read and the privileges required to update the system variable
    - COMMAND LINE: Yes/No     (whether this system variable can be controlled through a command line option or not)
    - DESCRIPTION: "<text describing the option that docs team can take as well>"
    - OBSERVABILITY: describe how the user can see to what this system variable is set to. 
      User must be able to see the current setting as configured and the runtime value. Sometimes the configured value
      may not be the same as the runtime value. User must be able to observe via an SQL session.
- If a new command line option is added, the following must be specified:
    - NAME: <name of the option>
    - VALUES: <allowed values>
    - DEFAULT: default value
    - DESCRIPTION: "<text describing the option that docs team can take as well>"
    - OBSERVABILITY: describe where the user can see that how this command line is configured to. User must be able to observe via an SQL session.
- If a new command is added, the following must be specified:
    - NAME: <name of the option>
    - VALUES: <allowed values>
    - PERSISTED: Yes or No
    - ENCRYPTED: Yes or No
    - REPLICATED: Yes or No
    - EFFECT: immediate or only affects newly created sessions
    - DESCRIPTION: "<text describing the option that docs team can take as well>"
    - OBSERVABILITY: describe where the user can see that this command was executed. If this command also configures part of the system, describe how the user can see the current setting as configured by the command execution and how the user can see what is the runtime value. Sometimes the configured value may not be the same as the runtime value. User must be able to observe via an SQL session.
- If a new parameter is added to CHANGE REPLICATION SOURCE TO, START REPLICA, STOP REPLICA, START GROUP_REPLICATION or STOP GROUP_REPLICATION, the following must be specified:
    - parameter name
    - default value
    - privileges needed to operate the new parameter
- If a new parameter is added to CHANGE REPLICATION SOURCE TO, in addition it must be specified what the behavior is when the parameter is reconfigured while replication threads are running. For instance, reconfiguring the new parameter while threads are running can result in:
    - error on reconfiguration - emit an error as reconfiguration cannot be donewhile threads are running.
    - deferred reconfiguration - accept new value but only takes effect on the next replication threads restart.
    - immediate reconfiguration - accept the new value and affect running threads immediately.
#### Observability
- This sub-sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must describe how the user monitors and observes runtime effects of the new feature.
    - Example, if the new feature introduces system variables, or other configuration parameters, that the server can change automatically during runtime, specify how the user monitors the current runtime value.
    - Must describe how the user observes the configured values of the new feature.
    - Example, if the new feature introduces new system variables, a user must be able to tell the value that he had configured, even if the server automatically changes the system variable value during runtime.
    - Must describe new error log messages.
    - Specify the error code and component that is affected in the new error log message.
    - Every new message must be actionable by the end user.
    - Every new message must not contain code level jargon or code artifact names.
    - Every new message must only use words that are consistent with the words used in system variable names, command line option names, parameter names and SQL keywords.
    - Must describe what status variables are added or removed.
    - Must describe what performance schema tables are added, removed or modified.
    - For every performance schema change specify the following for each column added:
        - column name
        - column type
        - column description
        - default value
    - For every performance schema table added specify:
        - reason why a new table is needed and why is the information not computed from existing performance schema tables via the sys schema
        - table name
        - table description
        - privileges to access the table- Must specify how mutexes, locks, condition variables, threads and memory instrumentation is affected.
    - New mutexes, locks, condition variables, threads and memory require new PFS keys.
    - Must specify new thread stages if any, in which case, the exact text of the thread stage must be in the specification.
#### Usage
- This sub-sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- If a new statement is introduced, or an existing one modified, the following must be specified:
    - Describe changes to existing statements or specify the new statements.
    - Specify the grammar for the new statements if needed.- Must describe how the end user enages the feature.- Must describe the workflow, including the statements user needs to type to actually use this feature. Ideally, should have mocks and examples of the feature used.
### Security
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must specify the security surface of the feature introduced.
- If new privileges are introduced, must specify them:
    - privilege name
    - user role that should have the privilege.
    - describe what the privilege grants or removes access to.
- If other authorization mechanisms are introduced, must specify them.
- Must specify new authentication schemes, procedures and algorithms, if any.
### Deploymnet and Installation
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must specify if new files are added to packages.
- Must specify if new files are installed in the system.
- Must specify if there are new header files. If there are, list them.
### Protocols
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"- Must describe changes to the MySQL protocol, if any.
- Must describe changes to the X protocol, if any.
- Must describe changes to the replication protocols, if any.- Must describe changes to the binary log format, if any.
- If new events created, list them and their on-the-wire format.- Must dpecify if any protocol change performed is not backward compatible.
- Must provide a compelling reason of why is it the protocol change not backward compatible.
### Failure Model
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must describe the failure model of the new feature.
- Must specify how a normal server restart affects the execution of the feature. 
  Does it resume its operation from where it was when the restart happened?
  - Must specify how an abnormal server restart affects the execution of the feature. 
      Does it resume its operation from where it was when the restart happened?
    - If the feature is related to replication, in particular to fail-over and crash-recoveyr, must specify:
    - whether the model is crash-recover or crash-stop.
    - how many MySQL servers can fail before the feature operation is affected- Must specify what is the behavior when the feature operates on boundary conditions.
- What are boundaries of the system that affect the normal feature execution and what is the expected behavior when those boundaries are reached.
        - Boundary conditions are exhausted disk space, exhausted memory, clock skews, network bursts, slow communication paths.
### Upgrade/Downgrade
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must specify the impact on upgrade/downgrade procedures.
- Specifies changes to on-disk file layout
- Specifies changes to over-the-wire protocols
- Specifies changes to procedures due to user interface changes
- Calls out deprecated functionality
- Highlights impact of removed functionality- Must specify upgrade path for impacted procedures- Must specify downgrade paths for impacted procedures
### Cross-version Replication
- This sub-section must always exist.
- In case there are no changes in this area, just write: "Not applicable"
- Must specify if there is impact on cross-version replication.
    - Lists which syntax has been removed and describes under which circumstances it can cause problems.
    - Lists incompatible cross-version changes and how can these be worked around.
## Low Level Design Review
- This section must always exist.
- This section contains specification of low level interfaces and modules. It does not include 
  code or implementation, but defines the APIs added, removed or modified.
### Block Diagram
- This sub-section is optional but recommended.
- This section contains a block diagram describing the changes to the different modules in the code base.
### Interface Specification
- This sub-section is mandatory every time there are APIs added, removed or modified.
- This section specifies and documents, using doxygen, relevant APIs added or modified.
### Implementation Steps
- This sub-section must always exist.
- Lists all components you are going to change.
- Lists the steps to implement the proposed changes.
### Test Plan
- This sub-section must always exist.
- Lists test to be done and which parts of the specification they cover.
- Lists all tests that are to be implemented.
- Lists all tests that are not to be implemented but may be added later.

## References

- Primary GitHub Issue: #<issue number>
- Related GitHub Issues: #<issue number>, #<issue number>
- Design review PR: #<pull request number>
- Implementation PRs: #<pull request number>, #<pull request number>
- Related WorkLogs, designs, source code, or external documentation

```