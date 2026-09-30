# SonarQube Secure Coding
* 2 days

## Outline

### Secure Coding and SonarQube Overview
* Secure Coding และ Shift-Left Security
  * Secure in Software Development Life Cycle
    * Secure by design
    * Development with secure coding and better code (coding standard)
    * Testing with secure test cases
* OWASP Top 10 for Web and API (2025)
  * Broken Access Control
  * Security Misconfiguration
  * Software Supply Chain Failures
  * Cryptographic Failures
  * Injection
  * Insecure Design
  * Authentication Failures
  * Software or Data Integrity Failures
  * Security Logging and Alerting Failures
  * Mishandling of Exceptional Conditions
* SAST(Static Application Security Testing) คืออะไร
  * Static Code Analysis
  * Scan code with coding standard and secret
  * Dependency check from OWASP
    * SBOM (Software Bill of Material)
    * Dependency Tracking
* SonarQube ecosystem
  * SonarQube Server
  * SonarScanner
  * SonarQube CLI
  * SonarQube for IDE หรือ SonarLint
* SonarQube Server
  * Issues
  * Security
  * Quality
  * Quality Gate
* SonarQube with OWASP
* Workshop :: JavaScript and .NET C#
  * Source code in Version control (Git)
  * Dependency check
  * Scan code and secret with Sonar Scanner and SonarQube CLI
  * Review and manage issues in SonarQube Server

### Workshop with Frontend (JavaScript)
* OWASP Web and API Security
  * Code smell
  * XSS
  * DOM XSS
  * Injection
  * SQL Injection
  * Command Injection
  * Path Traversal
  * SSRF
  * Hardcoded Secrets
  * Sensitive Information
  * Insecure Authentication
  * JWT
  * CORS
  * CSRF
* Design and create process of developer with SonarQube
  * Developer
  * Write code
  * Unit Test
  * SonarQube for IDE
  * SonarQube CLI
  * Fix Issues
  * Git Commit
  * SonarScanner
  * SonarQube Server
  * Quality Gate