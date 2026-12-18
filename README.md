# AWS Cloud Technical Essentials — Hands-on Notes

This repository contains practical notes and step-by-step lab instructions that accompany my AWS tutorial series on YouTube.

The exercises build and scale a sample employee-directory application on AWS. They document the console configuration and supporting commands used throughout the walkthrough, from foundational cloud resources to a load-balanced, auto-scaled application.

## Topics covered

- **Identity and access management:** IAM roles and instance profiles for EC2 workloads.
- **Storage and databases:** Amazon S3 buckets and bucket policies, plus DynamoDB tables and items.
- **Networking:** VPCs, public and private subnets, internet gateways, route tables, and subnet associations.
- **Compute:** EC2 instance provisioning and application bootstrap using user data.
- **Load balancing:** Application Load Balancer, target groups, listeners, and health checks.
- **Scaling:** EC2 launch templates and Auto Scaling groups integrated with the load balancer.

## YouTube tutorial series

Watch the companion playlist: [AWS tutorial series on YouTube](https://studio.youtube.com/playlist/PLiOKisJtnuNsfVFNx15YFYmmAhmsc_3me/edit).

## Repository structure

The lab notes are organized under `AWS Cloud Technical Essentials/`, with numbered Markdown files that follow the exercise sequence.

## How to use these notes

1. Open the topic you want to follow.
2. Work through the AWS console steps and command examples.
3. Replace example values and placeholders—such as AWS Region, account-specific identifiers, key pairs, and resource names—with values from your own environment.
4. Review the permissions and network exposure before creating resources.
5. Clean up lab resources when you finish to avoid unexpected AWS charges.

## Scope

This is an educational companion to a tutorial series, not a production-ready reference architecture. The examples are intended for guided learning; review security, IAM permissions, network access, availability, and cost implications before adapting them for real workloads.

