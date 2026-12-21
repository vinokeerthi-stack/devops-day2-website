🚀 Day 2 - Git + GitHub Deploy on AWS EC2
Name: Vinothkumar M KProject: DevOps Journey - Day 2Status: ✅ Live & VerifiedLive URL: http://3.107.72.188
Vanakkam! Naan Vinoth - DevOps Engineer. Day 2 la GitHub la irunthu code ah AWS Server ku deploy panni live panniten!🎯 Objective
Day 1 la manual ah echo pottu website create pannom. Day 2 la real DevOps workflow follow panni - GitHub la code vechu, Server la git pull panni website ah deploy pannanum. Update panna 2 min la live ku kondu varanum.
🛠️ Steps Followed
1. Connect to EC2bashssh -i "devops-key.pem" ec2-user@3.107.72.1882. Install Gitbashsudo su
dnf install git -y
git --version3. Create GitHub Repo
Repo: devops-day2-websiteCreated index.html with Dark Theme Portfolio Design4. Deploy Website via Gitbashcd /usr/share/nginx/html/
git clone https://github.com/vinokeerthi-stack/devops-day2-website.git .
systemctl restart nginx5. Update via Git Pull (Real Deployment)
GitHub la index.html ah edit panni, Server la pull panniten:bashcd /usr/share/nginx/html/
git pullBrowser Refresh panna pudhu update live aayiduchu!
🐛 Errors Faced & Fixed
Error 1: fatal: destination path '.' already exists
Reason: /usr/share/nginx/html/ folder empty ah illa, Nginx default files irunthuchu.
Fix:bashmkdir -p /tmp/nginx-backup
mv 404.html 50x.html icons index_nginx.html index_old.html nginx-logo.png poweredby.png /tmp/nginx-backup/
git clone https://github.com/vinokeerthi-stack/devops-day2-website.git .Error 2: Your local changes would be overwritten by merge
Reason: Server la yum, GitHub la yum index.html maathirunthuchu. Git confuse aayiduchu.
Fix:bashgit checkout -- index.html
git pullGolden Rule Learned: Server la code ah direct ah edit panna koodathu. GitHub la mattum edit pannanum, Server la git pull mattum thaan pannanum.
✅ Verification
http://3.107.72.188 - Website LiveDay 2 Done - Next Day 3! - Update via Git Pull Workinggit clone + git pull Workflow Tested
📸 Screenshot
