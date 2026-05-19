# devopsdemo
Git Training - DevOps
# DevOps Git Training - Assignment

This repository contains the work I completed as part of my Git training exercises on a Google Cloud Platform (GCP) Ubuntu VM. I created a GitHub account, set up a repository named **devopsdemo**, cloned it to my VM, installed Git and Vim, configured my username and email, and verified that the default branch was `main`. I then added two files (`File1.txt` and `File2.txt`), committed them with the message "My First Commit", and pushed the changes to GitHub successfully. Later, I created a new branch called `feature1`, added two more files (`File3.txt` and `File4.txt`), committed them with the message "My first feature1 commit", pushed the branch to GitHub, switched back to `main`, and merged the changes from `feature1` into `main` using a fast‑forward merge. After the merge, all files (`README.md`, `File1.txt`, `File2.txt`, `File3.txt`, and `File4.txt`) were present in the `main` branch.

The repository now contains the following files:  
- `README.md` – Documentation of the assignment and Git commands used.  
- `File1.txt` – Created in the first exercise.  
- `File2.txt` – Created in the first exercise.  
- `File3.txt` – Created in the second exercise.  
- `File4.txt` – Created in the second exercise.  

Below is a Git command cheat sheet that summarizes the operations I used throughout the assignment:

```bash
# Setup
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# Repository Operations
git clone <repo-url>        # Clone a repository
git status                  # Check current status
git branch                  # List branches
git checkout <branch>       # Switch to branch
git checkout -b <branch>    # Create and switch to new branch

# File Operations
vim File1.txt               # Create/edit a file
git add <file>              # Stage a file
git add .                   # Stage all changes

# Commit & Push
git commit -m "Message"     # Commit staged changes
git push origin <branch>    # Push commits to GitHub

# Merge
git checkout main           # Switch to main branch
git merge <branch>          # Merge branch into main
