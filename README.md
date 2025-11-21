# MASL Prototype Repository
Prototype for MASL - MCP Autonomous Software Lifecycle
Target: Hybrid Cloud + Jenkins + Backend Team

## Contents
- jenkins/Jenkinsfile : example Jenkins pipeline
- infra/terraform/main.tf : Terraform skeleton to provision infra
- src/ExampleService : Minimal .NET Web API (sample)
- scripts/confluence_to_jira.py : Template script to create Jira issues from Confluence page
- scripts/agent_engineer.py : Template script to create branch & PR on GitHub
- diagrams/masl_architecture.svg : High-level architecture diagram (SVG)

## How to use
1. Open `jenkins/Jenkinsfile` and adapt credentials and job names.
2. Fill `infra/terraform` with your cloud provider details and backend state.
3. Replace placeholders in scripts with your Confluence/Jira/GitHub tokens.
4. Run scripts to test automation flow in a sandbox repository.

## Notes
This prototype is intentionally minimal and safe — scripts contain placeholders and require you to provide credentials and review before running in production.
