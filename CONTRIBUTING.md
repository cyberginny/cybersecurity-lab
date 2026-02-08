# Contributing to Cybersecurity Lab

First off, thank you for considering contributing to this project! 🎉

This cybersecurity lab is a community-driven educational resource, and we welcome contributions from security enthusiasts, students, and professionals.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Contribution Guidelines](#contribution-guidelines)
- [Style Guidelines](#style-guidelines)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)

## 🤝 Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct:

- **Be respectful** and inclusive
- **Be patient** with newcomers
- **Be constructive** in feedback
- **Focus on education**, not malicious activities
- **Follow ethical guidelines** for security research

## 🎯 How Can I Contribute?

### 1. Reporting Bugs or Issues

Found a command that doesn't work? Documentation unclear?

- Check if the issue already exists in [Issues](../../issues)
- If not, create a new issue with:
  - Clear title describing the problem
  - Steps to reproduce
  - Expected vs actual behavior
  - Your environment (OS, AWS region, etc.)
  - Screenshots if applicable

**Example:**
```
Title: "ModSecurity installation fails on Ubuntu 22.04"

Description:
When running the command `sudo apt install -y libapache2-mod-security2`,
I get the following error: [error message]

Environment:
- Ubuntu 22.04 LTS
- AWS EC2 t2.micro
- Region: us-east-1

Steps to reproduce:
1. Fresh EC2 instance
2. Run update commands
3. Attempt ModSecurity installation
```

### 2. Suggesting Enhancements

Have an idea for improvement?

- Open an issue with the `enhancement` label
- Describe your suggestion clearly
- Explain why it would be useful
- Provide examples if possible

### 3. Contributing Documentation

Documentation improvements are always welcome:

- Fix typos or grammatical errors
- Clarify confusing sections
- Add missing steps or warnings
- Improve code examples
- Add troubleshooting tips
- Create video tutorials or screenshots

### 4. Contributing Code

Code contributions can include:

- Automation scripts
- Attack scenario scripts
- Log analysis tools
- Dashboard templates
- Terraform/Ansible configurations

### 5. Sharing Attack Scenarios

Document new attack scenarios:

- Create detailed write-ups
- Include step-by-step instructions
- Add expected results
- Explain defensive measures
- Follow the template in `attack-scenarios/`

## 🚀 Getting Started

### Fork and Clone

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/cybersecurity-lab.git
   cd cybersecurity-lab
   ```

3. **Add upstream** remote:
   ```bash
   git remote add upstream https://github.com/ORIGINAL_OWNER/cybersecurity-lab.git
   ```

4. **Create a branch** for your work:
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Test Your Changes

Before submitting:

1. **Test all commands** on a fresh EC2 instance
2. **Verify documentation** is clear and accurate
3. **Check for typos** and formatting issues
4. **Update relevant sections** of README if needed

## 📝 Contribution Guidelines

### Documentation Changes

- Use clear, concise language
- Include code examples where helpful
- Add warnings for potentially dangerous operations
- Use proper Markdown formatting
- Update table of contents if adding sections

### Code Contributions

- **Comment your code** thoroughly
- **Follow existing code style**
- **Test on Ubuntu 22.04 LTS** (primary target OS)
- **Include error handling**
- **Add usage examples** in comments

### Security Considerations

- **Never include** real credentials or IP addresses
- **Use placeholders** like `YOUR_IP`, `YOUR_PASSWORD`
- **Add warnings** for dangerous operations
- **Emphasize legal/ethical** use only
- **Test in isolated** environments only

## 🎨 Style Guidelines

### Markdown Formatting

```markdown
# H1 - Main sections only
## H2 - Subsections
### H3 - Sub-subsections

**Bold** for emphasis
*Italic* for terms
`code` for commands/variables

- Bullet points
1. Numbered lists

> Blockquotes for warnings

\```bash
# Code blocks with language
command here
\```
```

### Command Examples

Always include:
- Clear description of what the command does
- Expected output or result
- Any necessary prerequisites

**Good example:**
```markdown
#### Install Apache

This command installs the Apache web server:

\```bash
sudo apt install -y apache2
\```

Expected output: `apache2 is already the newest version` or installation progress
```

**Bad example:**
```markdown
Install apache: `sudo apt install apache2`
```

### Bash Scripts

```bash
#!/bin/bash
# Script: install-dvwa.sh
# Description: Automated DVWA installation
# Author: Your Name
# Date: 2026-02-08

set -e  # Exit on error

# Color codes for output
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m' # No Color

echo -e "${GREEN}Starting DVWA installation...${NC}"

# Your code here
```

### Python Scripts

```python
#!/usr/bin/env python3
"""
Script: log_analyzer.py
Description: Analyzes ModSecurity audit logs
Author: Your Name
Date: 2026-02-08
"""

import sys
import argparse

def main():
    """Main function"""
    # Your code here
    pass

if __name__ == "__main__":
    main()
```

## 💬 Commit Message Guidelines

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples

**Good commit messages:**
```
feat(waf): Add custom ModSecurity rules for API protection

- Added rate limiting rules
- Implemented JSON parsing validation
- Updated documentation with examples

Closes #42
```

```
fix(dvwa): Correct MySQL database creation steps

The previous steps were missing the FLUSH PRIVILEGES command,
causing authentication issues.

Fixes #38
```

```
docs(elk): Add troubleshooting section for Filebeat

Added common Filebeat issues and solutions based on user feedback.
```

**Bad commit messages:**
```
update
fixed stuff
changes
wip
```

## 🔄 Pull Request Process

### Before Submitting

1. ✅ **Update** from upstream:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. ✅ **Test** your changes thoroughly

3. ✅ **Update** documentation if needed

4. ✅ **Commit** with clear messages

5. ✅ **Push** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

### Creating the Pull Request

1. Go to the original repository on GitHub
2. Click **"New Pull Request"**
3. Select your fork and branch
4. Fill out the PR template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Enhancement

## Testing
Describe how you tested your changes

## Checklist
- [ ] Code follows project style
- [ ] Documentation updated
- [ ] Tested on Ubuntu 22.04
- [ ] No sensitive data included
- [ ] Commit messages are clear

## Screenshots (if applicable)
Add screenshots here

## Related Issues
Closes #issue_number
```

### Review Process

1. **Maintainer review** - Usually within 3-5 days
2. **Feedback** - Address any requested changes
3. **Approval** - Once approved, PR will be merged
4. **Celebrate** - You've contributed! 🎉

### After Your PR is Merged

1. **Pull** the latest changes:
   ```bash
   git checkout main
   git pull upstream main
   ```

2. **Delete** your feature branch:
   ```bash
   git branch -d feature/your-feature-name
   git push origin --delete feature/your-feature-name
   ```

## 🏆 Recognition

Contributors will be:
- Listed in the project README
- Credited in release notes
- Thanked in the community

## 📚 Resources

### Learning Resources
- [Markdown Guide](https://www.markdownguide.org/)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

### Security Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [HackTheBox](https://www.hackthebox.eu/)

## ❓ Questions?

- Open an [issue](../../issues) with the `question` label
- Check existing [discussions](../../discussions)
- Review the [FAQ](../../wiki/FAQ) (if available)

## 📧 Contact

For sensitive security issues, please email [maintainer email] instead of opening a public issue.

---

**Thank you for contributing to cybersecurity education! 🛡️**

Every contribution, no matter how small, makes a difference.

---

*Last Updated: February 2026*
