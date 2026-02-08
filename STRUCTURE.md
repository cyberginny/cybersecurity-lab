# Repository Structure Guide

This document describes the recommended folder structure for organizing your cybersecurity lab repository.

## Recommended Structure

```
cybersecurity-lab/
│
├── README.md                    # Main documentation (already created)
├── LICENSE                      # MIT License (already created)
├── .gitignore                  # Git ignore rules (already created)
│
├── docs/                       # Additional documentation
│   ├── architecture.md         # Detailed architecture diagrams
│   ├── troubleshooting.md      # Extended troubleshooting guide
│   └── screenshots/            # Screenshots for documentation
│
├── scripts/                    # Automation scripts
│   ├── setup/
│   │   ├── install-dvwa.sh    # DVWA installation script
│   │   ├── install-cowrie.sh  # Cowrie installation script
│   │   ├── install-waf.sh     # ModSecurity installation script
│   │   └── install-elk.sh     # ELK stack installation script
│   │
│   ├── attacks/
│   │   ├── sql-injection.py   # Automated SQL injection tests
│   │   ├── xss-tests.py       # XSS attack tests
│   │   └── port-scan.sh       # Nmap scanning scripts
│   │
│   └── monitoring/
│       ├── log-analyzer.py    # Log analysis scripts
│       └── alert-generator.sh # Alert generation
│
├── configs/                    # Configuration files
│   ├── apache/
│   │   └── dvwa.conf          # Apache virtual host config
│   │
│   ├── modsecurity/
│   │   ├── modsecurity.conf   # ModSecurity configuration
│   │   └── custom-rules.conf  # Custom WAF rules
│   │
│   ├── logstash/
│   │   └── beats-input.conf   # Logstash pipeline config
│   │
│   └── filebeat/
│       └── filebeat.yml       # Filebeat configuration
│
├── terraform/                  # Infrastructure as Code (optional)
│   ├── main.tf                # Main Terraform configuration
│   ├── variables.tf           # Variables
│   ├── outputs.tf             # Outputs
│   └── modules/
│       ├── vpc/
│       ├── ec2/
│       └── security-groups/
│
├── ansible/                    # Configuration Management (optional)
│   ├── playbooks/
│   │   ├── setup-dvwa.yml
│   │   ├── setup-elk.yml
│   │   └── setup-waf.yml
│   │
│   └── inventory/
│       └── hosts.ini
│
├── attack-scenarios/           # Documented attack scenarios
│   ├── scenario-01-sqli.md
│   ├── scenario-02-xss.md
│   ├── scenario-03-brute-force.md
│   └── scenario-04-command-injection.md
│
├── reports/                    # Analysis and findings
│   ├── templates/
│   │   └── pentest-report-template.md
│   │
│   └── samples/
│       └── sample-findings.md
│
└── resources/                  # Additional resources
    ├── wordlists/             # Password lists, etc.
    ├── payloads/              # Attack payloads
    └── cheatsheets/           # Quick reference guides

```

## Getting Started

### Option 1: Basic Setup (Recommended for Beginners)

If you're just starting, you only need:
```
cybersecurity-lab/
├── README.md
├── LICENSE
└── .gitignore
```

### Option 2: Intermediate Setup

Add scripts for automation:
```
cybersecurity-lab/
├── README.md
├── LICENSE
├── .gitignore
├── scripts/
│   └── setup/
└── configs/
```

### Option 3: Advanced Setup

Full repository with IaC and automation:
```
cybersecurity-lab/
├── [All folders as shown above]
```

## Creating Your Repository

### 1. Initialize Git Repository

```bash
# Create directory
mkdir cybersecurity-lab
cd cybersecurity-lab

# Initialize git
git init

# Copy your files
# (README.md, LICENSE, .gitignore)

# First commit
git add .
git commit -m "Initial commit: Cybersecurity lab documentation"
```

### 2. Create GitHub Repository

1. Go to GitHub.com
2. Click "New Repository"
3. Name: `cybersecurity-lab` (or your preferred name)
4. Description: "AWS-based cybersecurity testing lab with DVWA, Cowrie, WAF, and ELK Stack"
5. Choose: Public or Private
6. **DON'T** initialize with README (you already have one)
7. Click "Create repository"

### 3. Push to GitHub

```bash
# Add remote
git remote add origin https://github.com/YOUR_USERNAME/cybersecurity-lab.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Best Practices

### 1. Security
- ❌ **NEVER** commit:
  - AWS credentials
  - Private keys (.pem files)
  - Passwords or API keys
  - Real IP addresses (use placeholders)
  
- ✅ **ALWAYS**:
  - Use `.gitignore` properly
  - Review commits before pushing
  - Use environment variables for secrets

### 2. Documentation
- Keep README.md updated
- Add screenshots to `docs/screenshots/`
- Document all custom scripts
- Include setup instructions

### 3. Version Control
- Use meaningful commit messages
- Create branches for major changes
- Tag releases: `git tag -a v1.0 -m "Version 1.0"`
- Keep main branch stable

### 4. Collaboration
- Add CONTRIBUTING.md for contributors
- Use GitHub Issues for bugs/features
- Create Pull Request templates
- Add CODE_OF_CONDUCT.md

## Example Scripts to Add

### scripts/setup/install-dvwa.sh
```bash
#!/bin/bash
# Automated DVWA installation script
# (Extract commands from README.md Section 2)
```

### scripts/attacks/basic-nmap.sh
```bash
#!/bin/bash
# Automated Nmap scanning
TARGET=$1
nmap -A -T4 $TARGET > scan-results.txt
```

### terraform/main.tf
```hcl
# Terraform configuration for AWS infrastructure
# (For advanced users who want IaC)
```

## Repository Badges

Add these badges to your README.md:

```markdown
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![AWS](https://img.shields.io/badge/AWS-EC2-orange.svg)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420.svg)
![DVWA](https://img.shields.io/badge/DVWA-Latest-red.svg)
![ELK](https://img.shields.io/badge/ELK-8.x-005571.svg)
![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/cybersecurity-lab.svg)
![Forks](https://img.shields.io/github/forks/YOUR_USERNAME/cybersecurity-lab.svg)
![Issues](https://img.shields.io/github/issues/YOUR_USERNAME/cybersecurity-lab.svg)
```

## Maintenance

### Regular Updates
- Update dependencies versions in README
- Test all commands quarterly
- Update screenshots as UI changes
- Keep attack scenarios current

### Community Engagement
- Respond to issues within 48 hours
- Review pull requests weekly
- Update documentation based on feedback
- Share improvements with community

---

**Next Steps:**
1. Create the basic structure
2. Initialize git repository
3. Create GitHub repository
4. Push your code
5. Share with the community!
