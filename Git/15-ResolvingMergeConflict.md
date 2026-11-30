# Question 15: Resolving a Merge Conflict in the Website Title

# Start the merge and check conflicted files:

git merge feature/footer
git status

# Final content in index.html:

<title>TechSoft Student Portal</title>

# Complete the merge:

git add index.html
git commit -m "Resolve merge conflict in index.html"