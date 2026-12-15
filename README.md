# Big Data Processing Using Hadoop MapReduce

## CSV-to-TSV Conversion and Distributed Data Transformation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Hadoop](https://img.shields.io/badge/Apache_Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-EMR-orange?style=for-the-badge)
![MapReduce](https://img.shields.io/badge/MapReduce-Distributed_Processing-blue?style=for-the-badge)

## Overview

An academic big data processing project exploring
distributed data transformation using Apache Hadoop,
MapReduce, Python, and Amazon EMR.

The project investigates CSV-to-TSV conversion through
mapper and reducer implementations, delimiter
transformation, input file validation, and distributed
file processing.

The implementation explores different approaches to
processing structured text files and handling input
conditions before data transformation.

## Project Highlights

| Component | Details |
|---|---|
| Programming Language | Python |
| Distributed Processing | Apache Hadoop MapReduce |
| Cloud Platform | AWS EMR |
| Distributed Storage | HDFS |
| Python Framework | MRJob |
| Input Format | CSV and text files |
| Transformation | Delimiter replacement |
| Input Validation | File size and empty file checks |
| Documentation | Academic project report |

## Project Objectives

- Understand distributed data processing using Hadoop.
- Implement mapper and reducer operations in Python.
- Explore CSV-to-TSV delimiter transformation.
- Investigate distributed file processing using AWS EMR.
- Implement input file validation.
- Evaluate different input file scenarios.
- Understand resource constraints in distributed systems.

## System Architecture

```mermaid
flowchart TD
    A[CSV Input Files] --> B[Input File Validation]
    B --> C{File Requirements}
    C -->|Invalid Input| D[Validation Message]
    C -->|Accepted Input| E[Distributed Processing Environment]
    E --> F[Hadoop MapReduce]
    F --> G[Mapper Operations]
    G --> H[Delimiter Transformation]
    H --> I[Reducer Operations]
    I --> J[Transformed Output]
```

This diagram represents the intended processing workflow
explored in the academic project.

## Processing Components

### 1. Input File Processing

- Structured CSV input
- Text file processing
- Sample dataset generation
- Input file inspection
- File size evaluation

### 2. Input Validation

The project includes separate scripts for evaluating
different input conditions.

| Validation Scenario | Purpose |
|---|---|
| Empty file | Identify input files containing no data |
| File size | Evaluate input against a configured size threshold |
| No delimiters | Generate test data without comma delimiters |
| Standard CSV input | Evaluate delimiter transformation |

A 400 MB threshold was used in the original file size
validation scripts as a project-specific configuration.

### 3. Mapper Implementation

The mapper processes individual input records and
applies delimiter replacement operations.

The original project explores multiple mapper
implementations using the Python MRJob framework.

### 4. Reducer Implementation

The reducer processes mapper output and emits
transformed records.

The project demonstrates the separation of mapping
and reducing operations within the MapReduce model.

### 5. Distributed Processing Environment

The project explores Apache Hadoop and Amazon EMR
as environments for distributed data processing.

Separate implementation files are maintained for
the EMR environment.

## Testing Scenarios

| Scenario | Evaluation Focus |
|---|---|
| Standard CSV file | Delimiter transformation |
| Repeated records | Record-level processing |
| Empty file | Input validation |
| File without commas | Alternative input conditions |
| Files exceeding configured size | Resource constraints |
| Sample input datasets | Transformation behavior |

## Implementation Components

| File | Purpose |
|---|---|
| mapper.py | Mapper implementation and transformation |
| mapperinitial.py | Initial delimiter replacement implementation |
| reducer.py | Reducer implementation |
| r_reducer.py | Alternative reducer implementation |
| emptyfile.py | Empty file validation |
| sizetest.py | Input file size evaluation |
| nocomma.py | Test data generation without commas |
| filegen.py | Sample file generation |
| data.csv | Sample CSV dataset |
| input.txt | Sample text input |

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Big Data Processing | Apache Hadoop |
| Processing Model | MapReduce |
| Python Framework | MRJob |
| Distributed Storage | HDFS |
| Cloud Computing | Amazon EMR |
| Data Transformation | CSV and text processing |
| Validation | File inspection and size checks |

## Implementation Scope and Limitations

The original project contains several experimental
mapper implementations exploring comma removal and
space-based delimiter replacement.

These implementations demonstrate the principles
of distributed text transformation but should not
be considered a production-ready CSV-to-TSV parser.

The original scripts, test datasets, and academic
documentation are preserved in the source repository.

## Original Project Files

The complete original project directory is available in
the [Hadoop MapReduce Project](https://github.com/VaishDataRepo/Projects/tree/main/3.%20Big%20Data%20CSV%20to%20TSV%20Converter%20Using%20Hadoop%20MapReduce).

The directory includes:

- Python mapper and reducer implementations
- Input validation scripts
- Sample CSV and text datasets
- EMR implementation files
- Project requirements
- Final academic project report

## Key Learnings

- Fundamentals of distributed data processing.
- Implementation of mapper and reducer operations.
- Structured data transformation.
- Input validation before data processing.
- Distributed storage and cloud processing concepts.
- Understanding processing resource constraints.
- Developing big data applications using Python.

## Project Status

Completed graduate-level academic project as part
of the Master of Science in Computer Science program
at Illinois Institute of Technology.

This repository documents the completed academic work.
Original implementation files and supporting documents
remain available in the existing Projects repository.

## Author

**Vaishnavi Prasanna Shetty**

MS in Computer Science
Illinois Institute of Technology, Chicago

Data Engineer | Analytics & Applied AI | Information Systems

[LinkedIn](https://www.linkedin.com/in/vaishnavi-shetty-csgrad/) |
[GitHub](https://github.com/VaishDataRepo)
