# Cloud Automation Toolkit

A collection of production-ready cloud automation utilities for DevOps and SRE teams to improve cost efficiency, security posture, and operational reliability across cloud environments.

## Why this exists
As cloud adoption becomes a norm cloud environments, unused resources, misconfigurations, and manual operational tasks can silently increase cost and risk. This repository contains automation patterns implemented.

## Repo Architecture
```
cloud-automation-toolkit/
├── aws/
│   ├── cost-optimization/
│   │   ├── delete-stale-ebs-snapshots/
│   │   │   ├── lambda.py
│   │   │   ├── README.md
│   │   │   └── policy.json
│   │   ├── unused-elastic-ips/
│   │   └── orphaned-load-balancers/
│   ├── security/
│   │   ├── iam-access-key-rotation/
│   │   ├── public-s3-bucket-audit/
│   ├── operations/
│   │   ├── restart-stuck-ecs-tasks/
│   │   └── rds-storage-monitor/
│
└── README.md
```
