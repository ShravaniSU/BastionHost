# Secure AWS Bastion Host Architecture

## Project Overview
This project demonstrates how to design and deploy a secure network infrastructure on AWS. By implementing a Bastion Host (jump box), we ensure that backend servers located in a private subnet remain completely isolated from the public internet while remaining securely accessible to authorized administrators.

## Architecture Highlights
- **Custom VPC:** `10.0.0.0/16` network isolation.
- **Public Subnet (`10.0.1.0/24`):** Hosts the Bastion Server with controlled internet access via an Internet Gateway.
- **Private Subnet (`10.0.2.0/24`):** Houses the isolated application server with zero public IP exposure.
- **Security Group Hardening:** - Bastion only accepts SSH (`Port 22`) traffic originating from my specific local IP address.
  - Private Server strictly drops all traffic *unless* it originates from the Bastion Host's internal security group ID.

## How to Connect
Using local SSH configuration (`~/.ssh/config`), connections are seamlessly proxied using standard `ProxyJump` mechanics without storing sensitive private keys on the intermediate gateway:

## References & Acknowledgments
- This project implementation is based on the [roadmap.sh Bastion Host Project Guide](https://roadmap.sh/projects/bastion-host).

```bash
ssh private-server