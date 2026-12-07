# CW_Security
CoffeeWriter 어플리케이션의 보안 평가 및 강화 프로젝트입니다.
1. Project Overview

CW_Security is a security assessment project based on CoffeeWriter, a web application independently developed using React and Spring Boot.

The project focuses on analyzing application security, identifying potential vulnerabilities, evaluating infrastructure configurations, and implementing security improvements.

Rather than documenting development features, this project examines CoffeeWriter from a security engineering perspective.

Objectives

Analyze the existing application architecture and attack surface

Evaluate authentication and authorization mechanisms

Assess web application security risks

Review server, container, and network configurations

Implement security improvements and verify their effectiveness

2. Target System

CoffeeWriter is a web application consisting of a React frontend, Spring Boot backend, and MySQL database.

Component

Technology

Frontend

React

Backend

Spring Boot

Security Framework

Spring Security

Authentication

JWT / HttpOnly Cookie

Database

MySQL

Reverse Proxy

Nginx

Containerization

Docker Compose

Infrastructure

Linux / AWS

The architecture and configuration details will be verified against the actual source code and deployment environment.

3. Security Assessment Scope

3.1 Authentication

JWT authentication flow analysis

Token validation and expiration

HttpOnly Cookie security configuration

Authentication failure handling

3.2 Authorization

Role-Based Access Control (RBAC)

Protected API access control

Privilege escalation assessment

Server-side authorization verification

3.3 Web Application Security

Cross-Site Request Forgery (CSRF)

Cross-Origin Resource Sharing (CORS)

Cross-Site Scripting (XSS)

SQL Injection

Broken Access Control

3.4 Infrastructure Security

Docker network configuration

Nginx reverse proxy configuration

Linux server security

Environment variable and secret management

Service exposure and port configuration

3.5 Network Security

Network communication flow analysis

Exposed service identification

Access control and firewall configuration

External attack surface assessment

4. Assessment Methodology

System Architecture Analysis

Attack Surface Identification

Threat Modeling

Security Testing

Evidence Collection

Remediation and Hardening

Verification and Reporting

5. Repository Structure

CW_Security/
├── README.md
├── .gitignore
├── docs/
├── findings/
│   ├── authentication/
│   ├── authorization/
│   ├── web/
│   ├── infrastructure/
│   └── network/
├── evidence/
│   ├── screenshots/
│   ├── requests/
│   ├── logs/
│   └── test-results/
├── remediation/
│   ├── configuration/
│   └── verification/
└── reports/

6. Tools

Burp Suite

Nmap

Wireshark

OWASP ZAP

Docker

Linux

Git / GitHub

7. Project Status

Status: Planning / Initial Setup

The system architecture, security assessment plan, and testing scope are being documented.

Assessment findings and remediation results will be added after verification.

8. Disclaimer

This project is conducted for educational and portfolio purposes.

Security testing is performed only on systems owned by the author or systems for which explicit authorization has been obtained.

Credentials, secret keys, personal information, and other sensitive data are excluded from this repository.