04. Security Test Plan

1. Purpose

This document defines the security testing plan for the CoffeeWriter application.

The objective is to identify potential security weaknesses in authentication, authorization, web application logic, infrastructure configuration, and network exposure.

All tests must be performed against systems owned by the project or explicitly authorized for security assessment.

2. Scope

2.1 Application Security

Authentication and session management

Authorization and access control

JWT validation

Cookie security attributes

CSRF protection

CORS configuration

Cross-Site Scripting (XSS)

SQL Injection

Input validation

Information disclosure

2.2 Infrastructure Security

Nginx configuration

Docker container configuration

Environment variable and secret management

Linux permissions

Service exposure

2.3 Network Security

Open port identification

Service and version detection

Network access control

Unnecessary service exposure

3. Rules of Engagement

Perform testing only in authorized environments.

Prefer local or staging environments over production.

Use dedicated test accounts and non-sensitive test data.

Avoid destructive payloads and denial-of-service testing.

Do not access, modify, or disclose real user data.

Store evidence without passwords, tokens, or personal information.

Record test conditions and results accurately.

4. Test Environment

Item

Description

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

Operating System

Linux / AWS

Testing Tools

Burp Suite, Nmap, OWASP ZAP, Wireshark

Actual versions, network addresses, exposed ports, and deployment settings must be verified before testing.

5. Security Test Cases

5.1 Authentication

ID

Test Item

Verification Method

Expected Secure Result

Status

AUTH-01

Login validation

Test valid and invalid credentials

Invalid credentials are rejected

Not Tested

AUTH-02

JWT signature validation

Inspect token validation behavior

Invalid or modified tokens are rejected

Not Tested

AUTH-03

JWT expiration

Test expired token behavior

Expired tokens cannot authenticate requests

Not Tested

AUTH-04

Cookie security

Inspect Set-Cookie response headers

HttpOnly, Secure, and appropriate SameSite settings are applied

Not Tested

AUTH-05

Logout behavior

Test session and token behavior after logout

Logged-out sessions cannot continue authenticating

Not Tested

5.2 Authorization

ID

Test Item

Verification Method

Expected Secure Result

Status

AUTHZ-01

Unauthenticated access

Request protected APIs without authentication

Unauthorized requests are rejected

Not Tested

AUTHZ-02

Horizontal privilege escalation

Test access to another test user's resources

Users cannot access other users' private resources

Not Tested

AUTHZ-03

Vertical privilege escalation

Test USER access to ADMIN functions

Only authorized administrators can access admin functions

Not Tested

AUTHZ-04

Role manipulation

Modify client-controlled role information

Server-side authorization remains authoritative

Not Tested

5.3 Web Application Security

ID

Test Item

Verification Method

Expected Secure Result

Status

WEB-01

CSRF

Verify cross-site request protections for state-changing operations

Unauthorized cross-site requests are rejected or appropriately mitigated

Not Tested

WEB-02

CORS

Inspect allowed origins, methods, and credentials

Only explicitly trusted origins are allowed

Not Tested

WEB-03

XSS

Test input and output handling using harmless test strings

Untrusted input is safely encoded or sanitized

Not Tested

WEB-04

SQL Injection

Test input handling in database-backed endpoints

User input cannot alter SQL query structure

Not Tested

WEB-05

Input validation

Submit invalid and unexpected input types

Invalid input is rejected safely

Not Tested

WEB-06

Information disclosure

Inspect API responses and error messages

Sensitive internal information is not exposed

Not Tested

5.4 Infrastructure Security

ID

Test Item

Verification Method

Expected Secure Result

Status

INFRA-01

Nginx configuration

Review proxy and server configuration

Unnecessary exposure and insecure settings are avoided

Not Tested

INFRA-02

Docker port exposure

Inspect container port mappings

Only required services are externally accessible

Not Tested

INFRA-03

Secret management

Review environment and configuration files

Credentials and secrets are not committed to source control

Not Tested

INFRA-04

Linux permissions

Review file and directory permissions

Sensitive files have restricted access

Not Tested

INFRA-05

Security headers

Inspect HTTP response headers

Appropriate security headers are configured

Not Tested

5.5 Network Security

ID

Test Item

Verification Method

Expected Secure Result

Status

NET-01

Open port identification

Perform an authorized Nmap scan

Only required ports are exposed

Not Tested

NET-02

Service identification

Review service and version detection results

Unnecessary services and information exposure are minimized

Not Tested

NET-03

Network access control

Review firewall and cloud security group rules

Access is restricted to required sources and services

Not Tested

NET-04

Internal service exposure

Review Docker and host network paths

Internal-only services are not unnecessarily exposed

Not Tested

6. Testing Tools

Tool

Purpose

Burp Suite

HTTP request and response inspection

OWASP ZAP

Web application security testing

Nmap

Port scanning and service identification

Wireshark

Network traffic analysis

Docker CLI

Container and port configuration inspection

Linux CLI

System configuration and permission inspection

Browser Developer Tools

Cookie, header, and frontend behavior inspection

7. Evidence Collection

For each test, record the following information:

Test ID

Test date

Target component or endpoint

Test environment

Test procedure

Request and response evidence

Observed behavior

Expected behavior

Test result

Related screenshots or logs

Evidence must not contain real passwords, authentication tokens, or personal information.

8. Result Classification

Status

Meaning

Not Tested

Test has not been performed

Pass

Expected secure behavior was verified

Fail

A security weakness was reproduced

Needs Review

Evidence is insufficient or behavior is unclear

Not Applicable

The test does not apply to the component

A test must not be marked as Pass or Fail without sufficient evidence.

9. Finding Severity

Security findings will be prioritized according to:

Impact: potential damage to confidentiality, integrity, and availability.

Likelihood: how realistically the weakness can be exploited.

Exposure: whether the affected component is externally accessible.

Privilege required: whether authentication or elevated privileges are necessary.

Severity levels:

Critical

High

Medium

Low

Informational

CVSS may be used as an additional reference when appropriate.

10. Remediation and Retesting

For each confirmed finding:

Document the vulnerability and supporting evidence.

Identify the root cause.

Define a remediation strategy.

Apply the security improvement.

Repeat the original test.

Verify that the issue is resolved.

Check for unintended side effects.

11. Current Assessment Status

This document defines planned security tests.

No test result should be considered confirmed until the test has been performed and supporting evidence has been collected.

The assessment will proceed from architecture verification to authentication, authorization, web application, infrastructure, and network security testing.

