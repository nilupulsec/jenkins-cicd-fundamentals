
# Jenkins CI/CD Fundamentals

An academic DevOps project demonstrating the structure of a continuous integration and continuous delivery (CI/CD) pipeline using Jenkins.

## Project Overview

This project explores declarative Jenkins pipelines, automated build triggers and the integration of development, testing, security and deployment stages within a software delivery lifecycle.

## Pipeline Architecture

```mermaid
flowchart TD
    A[Source Code Change] --> B[SCM Polling]
    B --> C[Build]
    C --> D[Unit and Integration Tests]
    D --> E[Code Analysis]
    E --> F[Security Scan]
    F --> G[Deploy to Staging]
    G --> H[Staging Integration Tests]
    H --> I[Deploy to Production]
```

## Technologies

- Jenkins
- Declarative Pipeline
- Git and GitHub
- Windows Batch Commands
- SCM Polling

## Skills Demonstrated

- Structuring multi-stage CI/CD pipelines
- Configuring automated SCM polling triggers
- Understanding software build and testing workflows
- Integrating security scanning stages
- Understanding staging and production deployment workflows
- Troubleshooting Windows command syntax

## Repository Structure

| File | Description |
|---|---|
| Jenkinsfile.txt | Declarative Jenkins pipeline configuration |
| README.md | Project documentation |

## Project Scope

This is an introductory academic demonstration. Pipeline stages use simulated commands to illustrate the software delivery process rather than perform actual builds, security scans or deployments.

## Project History

Originally developed in September 2025 and migrated to this professional portfolio in December 2026, preserving the original Git commit history.

Original repository: https://github.com/nilupul990/jenkins-task1-demo

## Author

Nilupul Perera  
Cybersecurity Undergraduate | Victoria University, Australia
