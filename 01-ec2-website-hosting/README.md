# Project 1: Deploying and Hosting a Website on AWS EC2

## Project Overview

This project demonstrates how to deploy and host a website on an Amazon EC2 Linux server using Nginx.

The goal was to gain practical experience with cloud computing, Linux server administration, remote server access, and basic AWS networking.

## Technologies and Services Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu 24.04 LTS
- Nginx Web Server
- SSH
- Linux Command Line
- AWS Security Groups

## Architecture

A user accesses a website through the internet using the EC2 instance's public IPv4 address.

Traffic reaches the EC2 instance through its Security Group, which allows HTTP traffic on port 80.

## Implementation Steps

### 1. Launching an EC2 Instance
- Created an EC2 instance using Ubuntu 24.04 LTS.
- Selected the t3.micro instance type.
- Configured a key pair for secure SSH access.
- Configured network settings and a Security Group.

### 2. Connecting to the Server
Connected to the Ubuntu server remotely using SSH and a private key.

### 3. Installing Nginx
Updated the package repositories and installed Nginx.

### 4. Configuring the Website
Created a custom HTML website and placed it in the Nginx web directory.

### 5. Configuring Network Access
Configured the EC2 Security Group to allow HTTP traffic on port 80 and SSH access on port 22 from an authorized IP address.

### 6. Testing the Website
Accessed the website using the EC2 instance's public IPv4 address and verified that it loaded successfully.

## Skills Demonstrated

- Launching and managing EC2 instances.
- Connecting to Linux servers using SSH.
- Installing and managing web server software.
- Basic Linux administration.
- Configuring AWS Security Groups.
- Understanding public IP addresses and HTTP traffic.
- Deploying a website on cloud infrastructure.

## Key Learning Outcomes

I gained practical experience deploying a website on AWS and learned how cloud infrastructure, Linux servers, and network security work together to make an application accessible over the internet.

## Project Status

Completed.
