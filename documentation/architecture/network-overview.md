
# AWS Network Architecture Overview

## Project Objective

Design a secure AWS network architecture that
separates public-facing infrastructure from
internal workloads.

## Architecture Components

### Virtual Private Cloud (VPC)

Provides an isolated networking environment
for AWS resources.

### Public Subnets

Host resources that require controlled
internet connectivity.

### Private Subnets

Host internal workloads that should not
be directly accessible from the internet.

### Internet Gateway

Provides internet connectivity for resources
with appropriate public routing.

### Route Tables

Determine where network traffic is directed.

### Security Groups

Control inbound and outbound traffic
associated with AWS resources.

## Security Considerations

- Apply least-privilege network access.
- Avoid exposing internal workloads publicly.
- Restrict administrative access.
- Document network traffic requirements.

## Project Status

Architecture documentation in progress.
