# 🚀 Day 2 - Git + GitHub Deploy on AWS EC2

**Name:** Vinothkumar M K<br>
**Project:** DevOps Journey - Day 2<br>
**Status:** ✅ Live & Verified<br>
**Live URL:** http://3.107.72.188

> Vanakkam! Naan Vinoth - DevOps Engineer. Day 2 la GitHub la irunthu code ah AWS Server ku deploy panni live panniten!

## 🎯 Objective
Day 1 la manual ah echo pottu website create pannom. Day 2 la real DevOps workflow follow panni - GitHub la code vechu, Server la git pull panni website ah deploy pannanum.

## 🛠️ Steps Followed
**1. Connect to EC2**<br>
`ssh -i "devops-key.pem" ec2-user@3.107.72.188`

**2. Install Git**<br>
`dnf install git -y`

**3. Deploy via Git**<br>
`git clone https://github.com/vinokeerthi-stack/devops-day2-website.git .`

**4. Update via Git Pull**<br>
`git pull`

## 🐛 Errors Fixed
**Error 1:** destination path already exists - Pazhaya files ah /tmp/nginx-backup ku move panniten.<br>
**Error 2:** Your local changes would be overwritten - git checkout -- index.html pottu git pull panniten.<br>
**Golden Rule:** Server la direct edit panna koodathu. GitHub la mattum edit pannanum!

## ✅ Verification
- Website Live ✅
- Day 2 Done - Next Day 3! Update Working ✅

**Next:** Day 3 - Elastic IP + Nginx Config + Linux Monitoring
