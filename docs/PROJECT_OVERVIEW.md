# CodeGuard AI

## Project Title
CodeGuard AI - Intelligent Code Quality and Bug Detection Platform

## Project Overview
CodeGuard AI is a web-based static code analysis platform that helps developers identify potential coding errors, security issues, and code quality problems.
Users can submit source code for supported programming languages and view analysis results in a common dashboard.

## Supported Programming Languages
- Python
- Java
- JavaScript
- C
- C++

## Main Features
- Source code upload and analysis
- Programming language detection
- Static code analysis
- Bug and potential error detection
- Security issue identification
- Code quality suggestions
- Severity-based issue classification
- Results dashboard
- User authentication
- Analysis history

## Technology Stack
- Frontend: React, JavaScript, CSS
- Backend: Python, Django, Django REST Framework
- Database: MySQL
- Python analysis: Pylint and Bandit
- JavaScript analysis: ESLint
- Multi-language analysis: Semgrep

## Project Workflow
1. User uploads or submits source code.
2. The system identifies the programming language.
3. The backend routes the code to the appropriate analyzer.
4. The analyzer identifies potential issues.
5. Findings are converted into a common response format.
6. The frontend displays the results.
7. Analysis history can be stored for the user.

## Architecture
React Frontend -> Django REST API -> Analysis Engine -> Common Results Format -> Dashboard and History

## Security Considerations
- Never execute uploaded source code on the main application server.
- Validate uploaded files and restrict file sizes.
- Apply timeouts and resource limits to analysis tools.
- Protect user accounts and analysis history.
- Never expose passwords or secret keys.

## Project Goal
To provide developers with a simple platform for identifying potential code quality and security issues across multiple programming languages.
