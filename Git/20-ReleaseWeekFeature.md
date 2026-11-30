# Question 20: Release Week  Feature Branch to Production

# Create feature branch and commit changes:

git switch -c feature/invoice

git add invoice.c

git commit -m "Add invoice generation"

# Fetch and merge latest main:

git fetch origin

git merge origin/main

# Resolve conflict in invoice.c:

git add invoice.c

git commit -m "Resolve invoice merge conflict"

# Push feature branch:

git push -u origin feature/invoice

# Merge feature into main and push:

git switch main

git merge --no-ff feature/invoice -m "Merge feature/invoice into main"

git push origin main

# Delete feature branch locally and remotely:

git branch -d feature/invoice

git push origin --delete feature/invoice