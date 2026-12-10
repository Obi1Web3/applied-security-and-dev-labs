<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2800&pause=700&color=39FF14&center=true&vCenter=true&width=760&lines=root%40obi1web3%3A~%24+cd+applied-security-and-dev-labs;Loading+labs;CI%2FCD+%7C+Recon+%7C+MCP+%7C+Hackathon;Choose+a+lab." alt="Applied Security and Dev Labs" />

# Applied Security & Dev Labs

**Hands-on engineering labs covering full-stack cloud deployment, automated security reconnaissance, Web3 and AI agent integrations, and hackathon prototypes.**

</div>

---

## Overview

This repository is a curated collection of self-contained labs. Each lab is a small, reproducible project that demonstrates a specific workflow: shipping to production, mapping an attack surface, wiring an AI agent into a trading pipeline, or building a prototype under hackathon constraints.

Every lab lives in its own directory with its own `README.md`, dependencies, and run instructions. Nothing here is a monorepo with shared tooling—the goal is that you can read one lab without needing the others.

## Repository Index

| Lab | Directory | Focus Area & Stack |
| :--- | :--- | :--- |
| **01** | [`01-production-vercel-deployment-workflow`](./01-production-vercel-deployment-workflow) | CI/CD pipelines, environment management, and production Next.js deployment workflows |
| **02** | [`02-automated-recon-scanner`](./02-automated-recon-scanner) | Automated attack-surface enumeration and security reconnaissance tooling |
| **03** | [`03-quantpilot-mcp-trading-lab`](./03-quantpilot-mcp-trading-lab) | **QuantScript v2** strategies, **QuantPilot MCP** AI-agent config, and Hyperliquid perpetual volume estimator |
| **—** | [`Hackathon`](./Hackathon) | Rapid prototypes and hackathon builds |

## What Each Lab Covers

### Lab 01 — Production Vercel Deployment Workflow

Demonstrates a repeatable path from local development to a production Next.js deployment. Focus areas include environment variable management, preview versus production branches, and CI/CD checks that fail before a bad build ships.

### Lab 02 — Automated Recon Scanner

Demonstrates automated attack-surface enumeration. The lab focuses on planning scans, collecting results, and organizing findings so they can be reviewed rather than dumped as raw output.

### Lab 03 — QuantPilot MCP Trading Lab

Demonstrates how an AI agent connects to a trading workflow through the Model Context Protocol. It includes QuantScript v2 strategy examples, QuantPilot MCP agent configuration, and a Hyperliquid perpetual volume estimator.

### Hackathon — Rapid Prototypes

A holding directory for fast builds completed under time pressure. These are exploratory by design and should be read as prototypes, not production software.

## Quickstart

Navigate into any lab directory and follow its dedicated `README.md`:

```bash
git clone [https://github.com/Obi1Web3/applied-security-and-dev-labs.git](https://github.com/Obi1Web3/applied-security-and-dev-labs.git)
cd applied-security-and-dev-labs
```

```bash
cd 01-production-vercel-deployment-workflow
cat README.md
```

Repeat for any other lab:

```bash
cd ../02-automated-recon-scanner
cat README.md
```

## Requirements

Requirements vary by lab. In general you will need:

- Git
- Node.js and npm for the Next.js and MCP labs
- Python 3.10 or newer for scripting labs
- A Vercel account for Lab 01
- API keys for any external service a lab depends on

Each lab documents its own exact versions and dependencies.

## Conventions

- One directory per lab, named with a numeric prefix.
- Each lab has its own `README.md`, dependencies, and run instructions.
- Secrets go in a local `.env` file and are never committed.
- Hackathon work is isolated so it does not blur into the structured labs.

## Security and Responsible Use

Lab 02 involves reconnaissance tooling. Run it only against systems you own or have explicit written permission to test. Unauthorized scanning can violate law, provider terms of service, and the trust of the communities these labs are meant to serve.

None of these labs are production-hardened. Treat them as teaching material.

## Roadmap

- Add a shared lab template for consistent structure
- Add screenshots or terminal recordings per lab
- Add a status column marking each lab as complete or in progress
- Add links to write-ups for each completed lab

## Contributing

1. Fork the repository.
2. Create a branch for your lab or fix.
3. Follow the one-directory-per-lab convention.
4. Open a pull request with a short description.

## License

MIT License.
