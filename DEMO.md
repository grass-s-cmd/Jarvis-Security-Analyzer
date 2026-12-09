# Jarvis Security Analyzer - Demonstration

Developed by Ricki George.

## Execution Results

The application successfully connected to Qwen
and analyzed 10 SSH authentication log entries.

- Benign: 9
- Suspicious: 1
- Malicious: 0

## Generated Files

- results.csv
- results.json
- rule.txt

The generated Sigma rule detects failed SSH
password authentication attempts.

## Verification

- Unit tests: 5 passed
- Semgrep rules executed: 290
- Security findings: 0

## Future Improvements

Future improvements include faster batch processing,
additional detection formats, and improved validation
of AI-generated detection rules.

## Demonstration Screenshots

### 1. Command-Line Interface

### 2. Successful Log Analysis

### 3. Generated Sigma Detection Rule

### 4. Passing Unit Tests
