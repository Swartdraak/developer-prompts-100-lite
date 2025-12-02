# Developer Prompts - Lite Version

A sample collection of 17 high-impact prompts from the full 100-prompt collection.

---

## Category 1: Automation (3 Prompts)

### Prompt 1: File Organization Script
```
You are an expert Python automation engineer. Create a Python script that monitors a specified directory and automatically organizes files into subfolders based on their file extension. Include error handling, logging, and the ability to run as a background daemon. Use the watchdog library for file system monitoring.
```

### Prompt 2: Automated Backup System
```
You are an expert Python automation engineer. Create a Python script that performs incremental backups of specified directories to a destination location. Include compression, timestamp-based folder creation, retention policy (delete backups older than N days), and email notifications on completion or failure.
```

### Prompt 3: System Health Monitor
```
You are an expert Python automation engineer. Build a Python script that monitors system health metrics (CPU, memory, disk, network) and sends alerts when thresholds are exceeded. Use psutil for metrics collection and support multiple notification channels (email, Slack webhook, SMS).
```

---

## Category 2: Web Scraping & Data (3 Prompts)

### Prompt 4: Basic Web Scraper with BeautifulSoup
```
You are an expert Python web scraping engineer. Create a Python script using BeautifulSoup and requests that scrapes product information from an e-commerce website. Extract product names, prices, descriptions, and images. Include proper headers, rate limiting, and save results to CSV.
```

### Prompt 5: Dynamic Content Scraper with Selenium
```
You are an expert Python web scraping engineer. Build a Python script using Selenium that scrapes content from a JavaScript-rendered website. Handle page loading waits, infinite scrolling, and cookie consent popups. Include headless browser mode and screenshot capture for debugging.
```

### Prompt 6: Data Cleaning Pipeline
```
You are an expert Python data engineer. Write a Python script that cleans scraped data. Include handling of missing values, string normalization, date parsing, currency conversion, and outlier detection. Create a configurable pipeline that can be reused across different data sources.
```

---

## Category 3: APIs & Integrations (3 Prompts)

### Prompt 7: REST API Client Library
```
You are an expert Python API engineer. Create a Python client library for consuming a REST API. Include methods for all CRUD operations, proper error handling, request/response logging, and retry logic. Use dataclasses for response models and support both sync and async operations.
```

### Prompt 8: OAuth 2.0 Authentication Handler
```
You are an expert Python API engineer. Write a Python module that handles OAuth 2.0 authentication flows. Support authorization code, client credentials, and refresh token flows. Include secure token storage, automatic token refresh, and support for multiple OAuth providers.
```

### Prompt 9: Webhook Receiver
```
You are an expert Python API engineer. Create a Python Flask/FastAPI application that receives webhooks from external services. Include signature verification, payload validation, async processing using a job queue, and retry mechanism for failed processing. Log all incoming requests.
```

---

## Category 4: Debugging & Optimization (4 Prompts)

### Prompt 10: Debug Complex Error
```
You are an expert Python debugging specialist. Analyze the following error traceback and code. Identify the root cause, explain why the error occurred, provide a step-by-step fix, and suggest preventive measures to avoid similar issues. Consider edge cases and race conditions.

[Paste your code and error traceback here]
```

### Prompt 11: Performance Optimization Review
```
You are an expert Python performance engineer. Analyze the following code for performance bottlenecks. Consider time complexity, space complexity, I/O operations, and Python-specific optimizations. Provide benchmarked alternatives and explain the performance impact of each change.

[Paste your code here]
```

### Prompt 12: Database Query Optimization
```
You are an expert Python database performance engineer. Analyze the following database queries and ORM code. Identify N+1 query problems, missing indexes, inefficient joins, and connection issues. Provide optimized queries with explain plan analysis and indexing recommendations.

[Paste your database code here]
```

### Prompt 13: Exception Handling Audit
```
You are an expert Python debugging specialist. Review the following code for exception handling issues. Identify bare except clauses, swallowed exceptions, missing error logging, and improper error propagation. Provide improved exception handling with proper error categorization and recovery strategies.

[Paste your code here]
```

---

## Category 5: Refactoring & Documentation (4 Prompts)

### Prompt 14: Code Refactoring for Readability
```
You are an expert Python software architect. Refactor the following code for improved readability and maintainability. Apply Python best practices, improve naming conventions, extract functions where appropriate, and add type hints. Preserve existing functionality while making the code self-documenting.

[Paste your code here]
```

### Prompt 15: SOLID Principles Application
```
You are an expert Python software architect. Refactor the following code to adhere to SOLID principles. Identify violations of Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. Provide restructured code with explanations for each principle applied.

[Paste your code here]
```

### Prompt 16: README Documentation
```
You are an expert Python documentation specialist. Create a comprehensive README.md for the following Python project. Include project overview, features, installation instructions, usage examples, configuration options, API documentation, contributing guidelines, and license information.

[Paste your project structure and main code here]
```

### Prompt 17: Docstring Generation
```
You are an expert Python documentation specialist. Generate comprehensive Google-style docstrings for the following code. Include function/class descriptions, argument documentation with types, return value documentation, exception documentation, and usage examples. Follow PEP 257 conventions.

[Paste your code here]
```

---

## How to Use These Prompts

1. **Copy the entire prompt** including the role instruction
2. **Paste into your AI assistant** (ChatGPT, Gemini, Copilot)
3. **Add your specific context** where indicated with `[Paste your code here]`
4. **Iterate** on the response with follow-up prompts

---

## Want All 100 Prompts?

This Lite version contains just **17 prompts** from the full **100-prompt** collection.

The Full Version includes:
- 83 more unique prompts
- 5 category-specific .txt files for quick access
- Comprehensive usage guide for ChatGPT, Gemini, and Copilot
- Best practices for refining AI outputs
- Commercial usage rights

**See `UPGRADE_TO_FULL.md` to unlock the complete collection!**

---

© [Year] [Company Name]. All rights reserved.
