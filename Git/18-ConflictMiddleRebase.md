# Question 18: Conflict in the Middle of a Rebase

# Final content in pricing.c:

#define DISCOUNT_RATE 15

# Git commands:

git add pricing.c
git rebase --continue

# To cancel the rebase instead:

git rebase --abort