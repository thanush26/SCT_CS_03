# SCT_CS_03
This task involves building a command-line Python tool that evaluates the strength of a user-provided password. It checks for essential security criteria and provides feedback to help users improve their password hygiene.
Objective
Create a script that:
- Accepts user input for a password
- Evaluates the password against five key criteria:
- Minimum length (≥ 8 characters)
- At least one uppercase letter
- At least one lowercase letter
- At least one digit
- At least one special character
- Assigns a strength rating from Extremely Weak  to Very Strong 
- Displays suggestions for improvement if any criteria are missing
Concepts Covered
- Regular expressions (re module)
- Conditional logic and control flow
- Dictionaries and lists
- User input handling
- Basic terminal interaction
How to Run
python password_checker.py


Enter your password when prompted and receive a strength rating with improvement tips.
Sample Output
=== Password Strength Checker ===
Enter your password: Hello123

Password Strength: Strong 
Suggestions to improve:
- Include at least one special character.


Use Case
This task is ideal for:
- Practicing Python fundamentals
- Understanding password security basics
- Building interactive CLI tools
