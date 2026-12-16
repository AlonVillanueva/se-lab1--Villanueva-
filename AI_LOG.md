## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function average(grades) that returns the average of a list of numbers
- What it gave me:def average(grades):
    return sum(grades) / len(grades)
- What was wrong or missing: No try catch method to take ZeroDivision Errors from an empty list
- How I checked it: By using pytest to test the AI's code to pinpoint the error
- What I changed: adding try catch to the empty list function
