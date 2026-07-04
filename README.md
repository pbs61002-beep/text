1. System Update
sudo apt update
sudo apt upgrade -y
2. Git Install
sudo apt install git -y
3. Git Version Check
git --version
4. Git Configuration

अपना नाम और Email सेट करें:

git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

Configuration देखें:

git config --list
5. SSH Key Generate
ssh-keygen -t ed25519 -C "your_email@example.com"

यदि ed25519 सपोर्ट नहीं करता:

ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

Enter दबाएँ और पासफ्रेज़ चाहें तो सेट करें।

6. SSH Agent Start
eval "$(ssh-agent -s)"
7. Add SSH Key
ssh-add ~/.ssh/id_ed25519

या

ssh-add ~/.ssh/id_rsa
8. Copy Public Key
cat ~/.ssh/id_ed25519.pub

या

cat ~/.ssh/id_rsa.pub

पूरा आउटपुट कॉपी करके GitHub → Settings → SSH and GPG Keys → New SSH Key में पेस्ट करें।

9. Test GitHub SSH Connection
ssh -T git@github.com

यदि सफल हुआ तो ऐसा संदेश मिलेगा:

Hi username! You've successfully authenticated, but GitHub does not provide shell access.
10. Clone Repository
git clone git@github.com:username/repository.git

या HTTPS से:

git clone https://github.com/username/repository.git
11. Create New Repository
mkdir MyProject
cd MyProject
git init
12. Add Files
git add .
13. Commit
git commit -m "Initial Commit"
14. Rename Branch
git branch -M main
15. Add Remote Repository
git remote add origin git@github.com:username/repository.git

Check Remote:

git remote -v
16. Push Code
git push -u origin main
17. Pull Latest Code
git pull origin main
18. Check Status
git status
19. View Commit History
git log
20. Create New Branch
git checkout -b dev
21. Switch Branch
git checkout main
22. Merge Branch
git merge dev
23. Delete Branch
git branch -d dev
24. Push New Branch
git push origin dev
25. Clone Existing Repository via SSH
git clone git@github.com:username/project.git
DevOps में सबसे ज़्यादा उपयोग होने वाली Git Commands
git init
git clone
git status
git add .
git commit -m "message"
git push
git pull
git fetch
git branch
git checkout
git merge
git log
git remote -v
git stash
git tag
git diff
git reset --hard
git restore .
git config --list
