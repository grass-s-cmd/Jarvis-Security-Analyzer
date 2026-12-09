# Jarvis Security Analyzer

Developed by Ricki George.

## Overview
Jarvis Security Analyzer is an AI-powered security log analysis
tool that classifies log entries and generates
detection rules using Qwen.

## Features
- Automated security log classification
- Parallel batch processing
- CSV and JSON output
- Sigma detection rule generation
- Prompt injection defenses
- Automated unit testing and security scanning

## Installation
pip install -r requirements.txt

## Configuration
Set QWEN_BASE_URL and QWEN_API_KEY as environment
variables. Never commit credentials.

## Usage
python logtriage.py --help

python logtriage.py --input ssh_auth_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt

## Verified Results
- 10 log entries analyzed
- 9 benign entries
- 1 suspicious entry
- Sigma detection rule generated
- 5 unit tests passed
- 290 Semgrep rules executed
- 0 security findings reported

## Testing
python -m pytest -q

semgrep scan --config auto logtriage.py

## License
MIT License
