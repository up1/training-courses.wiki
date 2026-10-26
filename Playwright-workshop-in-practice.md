# Course :: Playwright workshop in practice (intermediate level)
* 2 days

### Target Audience
* QA Engineers and SDETs
* Developers

### Prerequisites
* Understand basic Playwright scripts and want to scale up to maintain robust, clean, and maintainable test suites

### Outline 

**Day 1: Scalable Test Architecture and Advanced Web Automation**
  * Module 1: Architecture Beyond the Basics & Robust Locators
    * Transitioning from brittle selectors to user-facing, role-based locators (getByRole, getByLabel, getByText and getByTestId)
    * Handling strict mode violations, multi-element matching, and dynamic filtering using .filter() and .has()
    * Mastering web-first assertions and auto-waiting psychology to completely eliminate hardcoded sleeps (waitForTimeout)
  * Module 2: Structural Patterns (POM and Custom Fixtures)
    * Designing a clean Page Object Model (POM)
      * Separating locators, user actions, and assertions 
    * Introduction to Playwright Custom Fixtures
      * Extending test capabilities and injecting modular context
    * Advanced fixture composition and managing resource scopes (scope: 'worker' vs 'test')
    * Designing business-action fixtures that read like specifications rather than procedural wrapper code
  * Module 3: Managing Authentication and Session State
    * Eliminating UI login overhead across test files using storageState
    * Implementing global setup scripts to cache authentication tokens and cookies securely
  * Module 4: Network Interception and Mocking
    * Intercepting and modifying network traffic (page.route())
    * Simulating sluggish networks, offline states, and mocking third-party dependencies or tricky error states (500/404 errors)
  * Module 5: Visual Regression and Component Testing
    * Implementing robust visual comparison testing
    * Handling dynamic elements, masking viewports, and tuning mismatch thresholds

**Day 2 :: Scaling and Robust Execution**

  * Module 6: Hybrid UI and API Testing Patterns (State Seeding)
    * Seeding test data directly through backend APIs before launching UI tests to optimize execution speed
    * Performing fast teardown and cleanup routines via API hooks
  * Module 7: Test Configuration and Parallelism
    * Crafting advanced multi-project configurations (playwright.config.ts) for multi-browser and multi-environment management
    * Managing local parallel execution, workers, and ensuring strict test isolation
  * Module 8: Distributed Execution, Sharding & Cloud Grids
    * Scaling test suites across multiple CI virtual machines using native sharding (--shard=1/4)
    * Managing database concurrency, data isolation, and artifact aggregation in large-scale CI environments
  * Module 9: Advanced Telemetry, Metrics & Custom Reporters
    * Extracting execution metrics, time-to-failure tracking, and writing custom Playwright reporters.
    * Analyzing trace artifacts programmatically to surface systemic application instability
  * Module 10: Diagnosing and Eliminating Flakiness at Scale
    * Root-cause analysis of test flakiness (network jitter, timeout configurations, race conditions).
    * Fine-tuning action timeouts, navigation thresholds, and intelligent retry strategies


