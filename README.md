# 🚀 Day 2 - Git + GitHub Deploy on AWS EC2

**Name:** Vinothkumar M K
**Project:** DevOps Journey - Day 2
**Status:** ✅ Live & Verified
**Live URL:** `http://3.107.72.188`

> Vanakkam! Naan Vinoth - DevOps Engineer. Day 2 la GitHub la irunthu code ah AWS Server ku deploy panni live panniten!

## 🎯 Objective

Day 1 la manual ah `echo` pottu website create pannom. Day 2 la real DevOps workflow follow panni - GitHub la code vechu, Server la `git pull` panni website ah deploy pannanum.

## 🛠️ Steps Followed

### 1. Connect to EC2
```bash
ssh -i "devops-key.pem" ec2-user@3.107.72.188

2. Install Gitbashsudo su
dnf install git -y
git --version

3. Deploy via Gitbashcd /usr/share/nginx/html/
git clone https://github.com/vinokeerthi-stack/devops-day2-website.git .
systemctl restart nginx4. Update via Git Pullbashcd /usr/share/nginx/html/
git pull

 Errors FixedError 1: destination path '.' already exists
Fix: Pazhaya Nginx files ah /tmp/nginx-backup/ ku move panniten.Error 2: Your local changes would be overwritten
Fix: git checkout -- index.html pottu git pull panniten.Golden Rule: Server la code ah direct ah edit panna koodathu. GitHub la mattum edit pannanum, Server la git pull mattum thaan!✅ VerificationWebsite LiveDay 2 Done - Next Day 3! Update WorkingNext: Day 3 - Elastic IP + Nginx Config + Linux Monitoring
