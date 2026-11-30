# Question 7: Keeping Passwords and Build Files Out of Git

# gitignore

config.env
build/
*.log
!audit.log

# git command

git status

git add main.c utils.c audit.log .gitignore

git commit -m "Add source files and gitignore"