# System Architecture

This document outlines the high-level architecture of the DevOps Platform Challenge.

## Repository Structure Diagram

The following diagram illustrates the relationship between code, infrastructure, and documentation within the repository.

```mermaid
graph TD
    %% Nodes
    Repo[Repository Root]
    
    subgraph Documentation
        Docs[docs/]
        ADR[decisions.md]
        Arch[architecture.md]
    end

    subgraph Application_Layer
        Apps[apps/]
        ServiceA[Service A]
        ServiceB[Service B]
    end

    subgraph Infrastructure_Layer
        Infra[infra/]
        Docker[Docker Configs]
        K8s[Kubernetes Manifests]
    end

    %% Relationships
    Repo --> Docs
    Repo --> Apps
    Repo --> Infra

    Docs --> ADR
    Docs --> Arch

    Apps --> ServiceA
    Apps --> ServiceB

    Infra --> Docker
    Infra --> K8s

    %% Styling
    classDef plain fill:#fff,stroke:#333,stroke-width:1px;
    class Repo,Docs,Apps,Infra plain;
