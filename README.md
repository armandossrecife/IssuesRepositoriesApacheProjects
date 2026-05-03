# Apache Projects Issues and Repositories Analysis with Google Colab

This repository contains a Google Colab workflow for mining an Apache software project repository and its Jira issue tracker to support the analysis of commits, critical files, issue reports, and Self-Admitted Technical Debt (SATD) evidence.

You can use the current script is configured for the **Apache ActiveMQ** project as base template of script and you can adapt to the other project (Cassandra, Hadoop and Kafka).

## Full scripts

* ../my_analysis_activemq.ipynb
* ../my_analysis_cassandra.ipynb
* ../my_analysis_hadoop.ipynb
* ../my_analysis_kafka.ipynb

## Overview

The notebook automates part of an empirical software engineering workflow focused on repository mining and issue analysis. It collects commit history from a GitHub repository, retrieves related issues from Apache Jira, identifies commits that modify critical source files, extracts SATD-related evidence from commit messages and code diffs, and prepares issue files for manual or semi-automatic inspection.

The workflow is useful for studies involving:

- Repository mining
- Issue tracker analysis
- Architectural Technical Debt (ATD)
- Self-Admitted Technical Debt (SATD)
- Critical file analysis
- Issue selection for manual inspection
- Dataset preparation for empirical software engineering research

## Target Project

The notebook is configured with the following project settings:

| Item | Value |
|---|---|
| Repository | Apache ActiveMQ |
| GitHub URL | `https://github.com/apache/activemq.git` |
| Local folder | `activemq` |
| Jira server | `https://issues.apache.org/jira` |
| Jira project key | `AMQ` |
| Analysis period | `2009-01-01` to `2023-10-04` |

## Main Goals

The script supports the following goals:

1. Clone and inspect an Apache Git repository.
2. Extract commits from a defined date range.
3. Filter commits that modify predefined critical files.
4. Retrieve issue reports from Apache Jira.
5. Match issue IDs mentioned in commit messages.
6. Build structured datasets using Pandas DataFrames.
7. Identify SATD evidence in commit messages and added diff lines.
8. Generate `.xlsx` files with intermediate datasets.
9. Select a statistically defined sample of issues for inspection.
10. Generate individual `.txt` files containing issue details.
11. Package the generated issue files into a `.zip` archive.

## Environment Setup

The notebook starts by cleaning previous execution artifacts and installing the required Python libraries:

```bash
pip install pydriller
pip install gitpython
pip install jira
```

It also uses the following Python libraries:

```python
os
re
time
shutil
random
pandas
scipy.stats
tqdm
pydriller
jira
matplotlib
cv2
```

## Required Credentials

The script connects to Apache Jira using basic authentication variables:

```python
os.environ['USERNAME'] = ''
os.environ['PASSWORD'] = ''
```

Before running the Jira extraction cells, configure these variables with valid credentials or adapt the Jira connection to anonymous access if supported.

## Critical Files

The workflow uses a predefined list of critical Java files from Apache ActiveMQ. These files are used to filter commits that may be more relevant for architectural or technical debt analysis.

Examples of critical files include:

```text
BrokerService.java
DemandForwardingBridgeSupport.java
TransportConnector.java
TopicSubscription.java
Queue.java
DurableTopicSubscription.java
QueueDispatchSelector.java
MessageQueue.java
```

These files can be customized according to the project or analysis strategy.

## Workflow

### 1. Repository Preparation

The notebook clones the Apache ActiveMQ repository and extracts basic Git history information:

```bash
git clone https://github.com/apache/activemq.git
git log --pretty="%H %s" > all_commits_msg.txt
git log --pretty="%H;%ai;%s" > all_commits_full.txt
```

It also displays the first and last commits available in the repository history.

### 2. Commit Extraction

The script extracts all commits from the configured date range using PyDriller.

For each commit, it collects:

- Commit hash
- Commit message
- Commit date
- Number of changed lines
- Number of modified files
- Modified file names
- File diffs

The full commit dataset is stored in memory and later converted into a Pandas DataFrame.

### 3. Critical File Filtering

The script filters commits that modify at least one critical file.

For each selected commit, it records:

- Commit hash
- Commit message
- Commit date
- Changed lines
- Number of files
- Critical files modified
- All modified files
- Diffs from critical files
- Diffs from all modified files

The resulting dataset is exported as:

```text
activemq_commits_with_critical_classes.xlsx
```

### 4. Jira Issue Extraction

The notebook connects to Apache Jira and retrieves issues from the `AMQ` project over the configured time interval.

To avoid large queries, the date range is split into blocks of 120 days. For each issue, the script extracts:

- Issue key
- Issue type
- Status
- Priority
- Summary
- Description
- Comments
- Created date
- Resolved date

The extracted issues are converted into a Pandas DataFrame for further analysis.

### 5. Commit-Issue Matching

The script searches commit messages for issue identifiers following the project pattern:

```text
AMQ-<number>
```

It then relates commits that modify critical files to Jira issues mentioned in commit messages.

This step produces a filtered issue dataset containing issues associated with commits that touched critical files.

### 6. Sample Size Calculation

The notebook calculates a statistically defined sample size using:

- Confidence level: `0.95`
- Margin of error: `0.05`
- Population proportion: `0.8`
- Population size: number of issues related to critical-file commits

In the analyzed execution, the issue population was 480 and the calculated sample size was 162.

### 7. Issue File Generation

The script randomly selects issues for inspection and generates one `.txt` file per selected issue.

Each file contains:

```text
issue_type
summary
description
status
comments
```

To keep files manageable, the script limits:

- Description to 1,000 characters
- Comments to 4,000 characters

The files are saved in the following folder:

```text
my_issues/
```

The folder is then compressed into:

```text
my_issues.zip
```

### 8. SATD Keyword Analysis

The notebook defines a SATD keyword set based on technical debt literature and additional architectural/quality-related terms.

The final keyword list contains 235 terms, including examples such as:

```text
TODO
FIXME
technical debt
architectural debt
architectural issue
design flaw
code smell
refactoring
scalability
performance
reliability
maintainability
tight coupling
lack of modularity
workaround
temporary solution
```

### 9. SATD in Commit Messages

The script analyzes commit messages and identifies commits containing SATD-related keywords.

This helps locate commits where developers may have explicitly mentioned technical debt, architectural concerns, maintainability problems, or implementation limitations.

### 10. SATD in Commit Diffs

The script also analyzes added lines in commit diffs.

It checks whether added Java comments contain SATD keywords. This step focuses on self-admitted technical debt introduced or modified in source code comments.

The resulting dataset includes:

- Commit hash
- Commit message
- Number of changed lines
- Number of modified files
- SATD keywords found
- Comment lines containing SATD evidence

The dataset is exported as:

```text
activemq_commit_diffs_satd.xlsx
```

## Main Outputs

The workflow generates the following main outputs:

| Output | Description |
|---|---|
| `install.log` | Log file with dependency installation details |
| `all_commits_msg.txt` | Commit hashes and messages |
| `all_commits_full.txt` | Commit hashes, dates, and messages |
| `activemq_commits_with_critical_classes.xlsx` | Commits that modified critical files |
| `issues_inspecao_<date>.txt` | List of selected issues for inspection |
| `my_issues/` | Folder containing one `.txt` file per selected issue |
| `my_issues.zip` | Compressed version of the selected issue files |
| `activemq_commit_diffs_satd.xlsx` | Commits with SATD evidence found in added diff comments |

## Dataset Structure

### Commit Dataset

The critical-file commit dataset contains the following columns:

| Column | Description |
|---|---|
| `hash` | Commit hash |
| `msg` | Commit message |
| `date` | Commit date |
| `lines` | Number of changed lines |
| `files` | Number of modified files |
| `critical_files` | Critical files modified by the commit |
| `modified_files` | All files modified by the commit |
| `diff_files` | Diffs related to critical files |
| `diff_files_modified_files` | Diffs for all modified files |

### Issue Dataset

The Jira issue dataset contains the following columns:

| Column | Description |
|---|---|
| `issue_key` | Jira issue key |
| `issue_type` | Type of issue, such as Bug, Improvement, or New Feature |
| `status` | Current issue status |
| `priority` | Jira priority |
| `summary` | Issue summary |
| `description` | Issue description |
| `comments` | Issue comments |
| `created_date` | Issue creation date |
| `resolved_date` | Issue resolution date |

### SATD Diff Dataset

The SATD diff dataset contains the following columns:

| Column | Description |
|---|---|
| `commit` | Commit hash |
| `msg` | Commit message |
| `lines` | Number of changed lines |
| `files` | Number of modified files |
| `keywords` | SATD keywords found |
| `comments` | Added Java comment lines containing SATD evidence |

## How to Run

1. Open the notebook in Google Colab.
2. Configure the repository and Jira project variables if needed.
3. Add Jira credentials or adapt the Jira connection mode.
4. Run the environment setup cells.
5. Clone the target repository.
6. Execute the commit extraction cells.
7. Execute the critical-file filtering cells.
8. Execute the Jira issue extraction cells.
9. Run the commit-issue matching step.
10. Generate the sample of issues for inspection.
11. Export the issue files and SATD datasets.

## How to Adapt to Another Apache Project

To analyze another Apache project, update the following variables:

```python
my_repository = '<local_repository_folder>'
url_to_repository = '<github_repository_url>'
ISSUE_TRACKER_PROJECT = '<jira_project_key>'
lista_arquivos_criticos = [
    '<CriticalFile1.java>',
    '<CriticalFile2.java>'
]
start_date = datetime(<year>, <month>, <day>, 0, 0, 0)
end_date = datetime(<year>, <month>, <day>, 0, 0, 0)
```

For example, for another Apache project, replace the repository URL, Jira key, and critical file list according to the new project context.

## Research Context

This notebook supports empirical studies on the relationship between issue reports, commits, critical source files, and technical debt evidence. It is especially useful for preparing datasets for manual inspection of architectural impact and architectural technical debt in Apache projects.

## References Used in the Notebook

The SATD analysis is based on concepts and keyword evidence from the technical debt literature, including:

1. Rantala, L., & Mäntylä, M. (2020). *Predicting technical debt from commit contents: reproduction and extension with automated feature selection*. Software Quality Journal.
2. Li, Y., Soliman, M., & Avgeriou, P. (2023). *Automatic identification of self-admitted technical debt from four different sources*. Empirical Software Engineering.
3. Potdar, A., & Shihab, E. (2014). *An exploratory study on self-admitted technical debt*. IEEE International Conference on Software Maintenance and Evolution.

## Notes

- The workflow is designed for research and dataset preparation, not for production monitoring.
- The random issue selection step may produce different samples across executions unless a fixed random seed is configured.
- The list of critical files should be validated for each target project.
- SATD keyword matching is lexical and may require manual validation to reduce false positives.
- The script can be extended to include architectural impact classification, agreement analysis, and Cohen’s Kappa validation.
