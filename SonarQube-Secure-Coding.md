# SonarQube Secure Coding
* 2 days

## Outline

### Secure Coding and SonarQube Overview
* Secure Coding และ Shift-Left Security
  * Quality vs Quantity
  * Secure in Software Development Life Cycle
    * Secure by design
    * Development with secure coding and better code (coding standard)
    * Testing with secure test cases
    * Automated code review
  * All about feedback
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
  * SonarQube Limitations
* SonarQube Server
  * Issues
  * Security
  * Quality
  * Quality Gate
* Working with Sonar Scanner
  * Installation
  * Configuration
    * File sonar-project.properties
* Working with SonarQube CLI
  * Installation
  * Configuration
* SonarQube with OWASP
  * Manage rules or quality gate
  * SonarQube's Security Philosophy
    * How SonarQube categorizes security findings into Vulnerabilities (fix now) and Security Hotspots (review required)
  * Configuring SonarQube for OWASP Compliance
    * OWASP Quality Profiles
    * Tuning the Engine
      * Reducing false positives by tailoring injection and cryptography rules to your specific framework
  * Deep Dive into Code Vulnerabilities & Remediations
    * Injection Attacks: Identifying and fixing SQL injection, Cross-Site Scripting (XSS), and Command Injection
    * Broken Access Control & Auth: Spotting hardcoded credentials, weak hashing algorithms, and insecure direct object references (IDOR)
    * Insecure Deserialization & XML: Detecting unsafe data parsing risks (e.g., XXE injection) before they hit production
* Workshop :: JavaScript and .NET C#
  * Source code in Version control (Git)
  * SonarQube for IDE or SonarLint
  * Dependency check
  * Scan code and secret with Sonar Scanner and SonarQube CLI
  * Review and manage issues in SonarQube Server

### Workshop with Frontend and Backend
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