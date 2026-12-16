# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
Actual Problem: The total in the scores.py file doesn't start with 0 for every student, rather adds upon old student's marks
Cause: It is caused becuase of total = 0 was given inside the loop, which doesn't reset total to 0 for every new student.
Fix: Taking the total = 0 line before the loop, and placing it outsite makes the code to set total = 0 for every new student.
Commands: I used find, grep anol to find the files and lines, python3 'filename' to run python apps.
Limit: Non-Integers inputs are not tested, marks with different range isn't tested.


