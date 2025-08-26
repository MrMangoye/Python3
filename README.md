This repository contains two beginner-friendly Python scripts that demonstrate basic programming concepts: conditional logic, function usage, and user input handling.
1. calculate_discount.py
Purpose:
Calculates the final price of an item based on a discount percentage. Applies the discount only if it's 20% or higher.
Key Features:
- Uses a function calculate_discount(price, discount_percent)
- Applies conditional logic to determine whether a discount should be applied
- Accepts user input for price and discount
- Outputs the final price with or without discount
Sample Logic:
if discount_percent >= 20:
    final_price = price - (price * discount_percent / 100)
else:
    final_price = price



2. git_push_guide.txt
Purpose:
Provides a step-by-step guide for pushing code to a Git repository using Command Prompt or PowerShell (not Git Bash).
Key Steps:
- Initialize a Git repo (git init)
- Add remote origin (git remote add origin <URL>)
- Stage and commit changes (git add ., git commit -m "message")
- Push to remote (git push -u origin main)
- Rename branch from master to main (git branch -m master main)
