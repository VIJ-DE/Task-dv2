# Task-dv2
Git &amp; GitHub fundamentals 
# Configure Git (one time only)
git config --global user.name "Your Name"
git config --global user.email "yourmail@gmail.com"

# Create project folder and initialize git
mkdir task-2-git
cd task-2-git
git init

# Create file and first commit
echo "This is my first Git commit" > file1.txt
git status
git add file1.txt
git commit -m "Initial commit"

# Rename branch to main
git branch -M main

# Add GitHub remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/task-2-git.git

# Push to GitHub
git push -u origin main

# Create new branch
git checkout -b feature-branch

# Make changes in feature branch
echo "This line is added in feature branch" >> file1.txt
git add file1.txt
git commit -m "Updated file in feature branch"

# Merge feature branch to main
git checkout main
git merge feature-branch
git push

# View commit history
git log --oneline

# Rollback practice (example)
# git reset --hard HEAD~1
# git checkout <commit-id>
