# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it responsibly.

**Do not open a public issue.**

Instead, email **sumi@greenlight.dev** with:
- A description of the vulnerability
- Steps to reproduce
- Impact assessment

You will receive a response within 48 hours. We will work with you to understand and address the issue before any public disclosure.

## Scope

This project is a set of Claude Code skill definitions (markdown files). It does not include:
- Executable code
- API endpoints
- Authentication mechanisms
- Data storage

The primary security considerations are:
- **Prompt injection**: Skill files are instructions for an AI agent. If you find a way to cause unintended behavior through crafted artifact content, please report it.
- **Information leakage**: If any file contains information that should not be public, please report it immediately.
