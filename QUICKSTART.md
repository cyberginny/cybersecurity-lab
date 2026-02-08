# ⚡ Quick Start Guide

Get your cybersecurity lab up and running in under 30 minutes!

## 🎯 Prerequisites Checklist

Before starting, ensure you have:

- [ ] AWS account with billing set up
- [ ] Basic terminal/command line knowledge
- [ ] 1-2 hours of free time for initial setup
- [ ] Nmap installed on your local machine (for testing)

## 🚀 Option 1: Minimal Setup (15 minutes)

Perfect for quick testing or learning basics.

### What You'll Get
- ✅ DVWA vulnerable web app
- ✅ Basic security group configuration
- ✅ Ability to run simple attacks

### Steps

1. **Launch EC2 Instance**
   ```
   Name: DVWA-Server
   AMI: Ubuntu 22.04 LTS
   Type: t2.micro
   VPC: Default or create Security-Lab-VPC
   Subnet: Public
   Public IP: Enable
   ```

2. **Configure Security Group**
   - Port 22 (SSH) from My IP
   - Port 80 (HTTP) from 0.0.0.0/0

3. **Connect and Install DVWA** (5 minutes)
   ```bash
   # Copy and paste all commands from Section 2 of README
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y apache2 mysql-server php php-mysqli php-gd libapache2-mod-php git
   # ... (continue with all DVWA installation commands)
   ```

4. **Access DVWA**
   ```
   http://YOUR_PUBLIC_IP/DVWA
   Login: admin / password
   ```

5. **Run Your First Attack**
   ```bash
   # From your local machine
   nmap YOUR_PUBLIC_IP
   ```

**Total Time: ~15 minutes**

---

## 🛡️ Option 2: Standard Setup (45 minutes)

Includes DVWA + Honeypot + WAF - the recommended starting point.

### What You'll Get
- ✅ DVWA vulnerable web app
- ✅ Cowrie SSH honeypot
- ✅ ModSecurity WAF
- ✅ Multiple attack vectors to test

### Steps

1. **Follow Option 1** (DVWA setup)

2. **Install Cowrie Honeypot** (10 minutes)
   ```bash
   # Add port 2222 to security group first!
   # Then follow Section 3 of README
   ```

3. **Install ModSecurity WAF** (15 minutes)
   ```bash
   # Follow Section 5 of README
   sudo apt install -y libapache2-mod-security2
   # ... (continue with WAF setup)
   ```

4. **Test Everything**
   - Try SQL injection (should be blocked by WAF)
   - Try SSH to port 2222 (logged by Cowrie)
   - Check logs

**Total Time: ~45 minutes**

---

## 🔥 Option 3: Full Setup (2 hours)

Complete lab with centralized logging and monitoring.

### What You'll Get
- ✅ Everything from Option 2
- ✅ ELK Stack (Elasticsearch, Logstash, Kibana)
- ✅ Centralized logging
- ✅ Visual dashboards
- ✅ Professional monitoring setup

### Steps

1. **Follow Option 2** (DVWA + Honeypot + WAF)

2. **Launch ELK Instance** (10 minutes)
   ```
   Name: ELK-Stack-Server
   Type: t2.medium (or t2.large)
   Storage: 20 GiB
   ```

3. **Install ELK Stack** (60 minutes)
   ```bash
   # Follow Section 6 of README
   # Save Elasticsearch password!
   ```

4. **Configure Filebeat on DVWA** (15 minutes)
   ```bash
   # Install and configure Filebeat
   # Point to ELK server
   ```

5. **Create Kibana Dashboards** (15 minutes)
   - Create index patterns
   - Build visualizations
   - Set up monitoring dashboard

**Total Time: ~2 hours**

---

## 📋 Step-by-Step Checklist

Use this checklist to track your progress:

### Phase 1: Infrastructure
- [ ] AWS account ready
- [ ] VPC created (or using default)
- [ ] Public subnet configured
- [ ] Key pair created
- [ ] Security groups configured

### Phase 2: DVWA Server
- [ ] EC2 instance launched
- [ ] Connected via SSH
- [ ] Apache installed
- [ ] MySQL configured
- [ ] DVWA downloaded and installed
- [ ] DVWA accessible via browser
- [ ] Security level set to "Low"

### Phase 3: Cowrie Honeypot (Optional)
- [ ] Port 2222 added to security group
- [ ] Cowrie user created
- [ ] Cowrie installed
- [ ] Cowrie started successfully
- [ ] Tested SSH connection
- [ ] Logs visible

### Phase 4: ModSecurity WAF (Optional)
- [ ] ModSecurity installed
- [ ] OWASP CRS downloaded
- [ ] Configuration updated
- [ ] Apache restarted
- [ ] Test attack blocked
- [ ] Logs generating

### Phase 5: ELK Stack (Optional)
- [ ] ELK instance launched
- [ ] Elasticsearch installed
- [ ] Password saved
- [ ] Kibana accessible
- [ ] Logstash configured
- [ ] Filebeat installed on DVWA
- [ ] Logs flowing to ELK
- [ ] Dashboards created

### Phase 6: Testing
- [ ] Nmap scan completed
- [ ] SQL injection tested
- [ ] XSS tested
- [ ] Honeypot logging attacks
- [ ] WAF blocking attacks
- [ ] ELK displaying logs

---

## 🎓 Learning Path

### Week 1: Basics
- Set up DVWA (Option 1)
- Learn about SQL injection
- Practice basic Nmap scans
- Understand web vulnerabilities

### Week 2: Defense
- Add ModSecurity WAF
- Configure security rules
- Test attack blocking
- Analyze WAF logs

### Week 3: Monitoring
- Deploy honeypot
- Study attacker behavior
- Learn log analysis
- Practice incident detection

### Week 4: Advanced
- Deploy ELK stack
- Create custom dashboards
- Automate attack detection
- Build response playbooks

---

## 🚨 Common First-Time Issues

### Issue 1: Can't Connect to Instance
**Solution:**
- Check security group has port 22 from your IP
- Verify public IP is assigned
- Ensure instance is in public subnet

### Issue 2: DVWA Shows Errors
**Solution:**
```bash
# Check Apache status
sudo systemctl status apache2

# Check MySQL status
sudo systemctl status mysql

# View error logs
sudo tail -f /var/log/apache2/error.log
```

### Issue 3: WAF Blocks Everything
**Solution:**
```bash
# Temporarily disable for DVWA testing
sudo nano /etc/apache2/sites-available/dvwa.conf

# Add inside <Directory>:
<IfModule security2_module>
    SecRuleEngine Off
</IfModule>
```

### Issue 4: ELK Out of Memory
**Solution:**
- Use t2.medium minimum
- Or configure heap size:
```bash
sudo nano /etc/elasticsearch/jvm.options
# Set: -Xms1g -Xmx1g
```

---

## 💰 Cost Estimation

### Minimal Setup (Option 1)
- **Instance:** t2.micro (Free tier eligible)
- **Storage:** 8 GB ($0.80/month)
- **Data Transfer:** Minimal
- **Est. Monthly Cost:** $0-5 (if free tier available)

### Standard Setup (Option 2)
- **Instance:** t2.small ($17/month)
- **Storage:** 16 GB ($1.60/month)
- **Data Transfer:** Low
- **Est. Monthly Cost:** $18-20

### Full Setup (Option 3)
- **DVWA Instance:** t2.small ($17/month)
- **ELK Instance:** t2.medium ($34/month)
- **Storage:** 28 GB total ($2.80/month)
- **Data Transfer:** Moderate ($5-10/month)
- **Est. Monthly Cost:** $55-65

**Cost Saving Tips:**
- Stop instances when not in use
- Use free tier if available
- Delete unused snapshots
- Set up billing alerts

---

## 📖 Next Steps After Setup

1. **Read the Full README**
   - Understand all attack types
   - Learn defensive measures
   - Study log analysis

2. **Practice Attack Scenarios**
   - Start with SQL injection
   - Move to XSS attacks
   - Try command injection
   - Attempt file uploads

3. **Analyze Logs**
   - Study Apache logs
   - Review WAF blocks
   - Examine honeypot captures
   - Build ELK dashboards

4. **Customize Your Lab**
   - Add custom WAF rules
   - Create automation scripts
   - Build attack scenarios
   - Document findings

5. **Share Your Knowledge**
   - Write blog posts
   - Create tutorials
   - Contribute to repo
   - Help others learn

---

## 🔗 Quick Links

- **Main README:** [README.md](README.md)
- **Full Documentation:** All sections in README
- **Troubleshooting:** [README.md#troubleshooting](README.md#troubleshooting)
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 🆘 Getting Help

**Stuck? Try these in order:**

1. **Check the Troubleshooting section** in README.md
2. **Search existing Issues** on GitHub
3. **Review system logs:**
   ```bash
   sudo journalctl -xe
   sudo tail -f /var/log/syslog
   ```
4. **Ask for help** by opening a new Issue

---

## ✅ Success Criteria

You'll know your setup is successful when:

- [ ] You can access DVWA via browser
- [ ] SQL injection returns database data
- [ ] Nmap shows open ports
- [ ] (If WAF) Attacks are blocked and logged
- [ ] (If honeypot) SSH attempts are captured
- [ ] (If ELK) Logs appear in Kibana

---

**Ready to start? Pick your option above and dive in!** 🚀

Remember: This is a learning environment. Make mistakes, break things, and learn from them!

---

*Questions? Check the [FAQ](README.md#troubleshooting) or open an [Issue](../../issues)*
