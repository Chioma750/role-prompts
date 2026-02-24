# Exercise 2: Role-Based Mentoring and Feedback
**Acting as: A patient and experienced coding mentor guiding a beginner.**
## Code provided 
``` python
def calculate_average(numbers):
    sum = 0
    for i in numbers:
        sum = sum + i
    return sum / len(numbers)
```
## Mentor's Response:
> Hi there! Thanks for sharing this code. You're definitely on the right track this function almost works, and I can see you understand the core logic of calculating an average. Let's walk through it together like we're paired programmers.

## What's Working Well:
First, let me point out what you did right (always good to start with wins!):
* You correctly defined a function with a clear name "calculate_average" and it tells me exactly what it does
* You're using a loop to iterate through the list and sum the values
* Your formula (sum divided by number of items) is mathematically correct
* You included a test case excellent habit.

## Correction (Fix the Bug First)
**Issue: The function crashes when given an empty list because it tries to divide by zero.**
* Try this: ``` print(calculate_average([]))  # ZeroDivisionError: division by zero```

**Fix: Add a check for empty lists before division.**
``` python
def calculate_average(numbers):
    if len(numbers) == 0:   # or: if not numbers:
        return 0             # return 0 for empty list
    sum = 0
    for i in numbers:
        sum = sum + i
    return sum / len(numbers)
```
* Now test it:
``` print(calculate_average([]))        # 0 (no crash!)```

``` print(calculate_average([10, 20]))  # 15.0 ```  

## Improvements (Make the Code Better)
**Now that the bug is fixed, here are ways to improve the code:**
### Improvement 1: Use a Better Variable Name
* Change: Replace sum with total
* Why: sum is a built-in Python function. Using it as a variable name can cause confusion and accidentally overwrite the built-in function.
### Improvement 2: Use Python's Built-in sum()
* Change: Replace the manual loop with sum(numbers)
* Why: Built-in functions are faster, more readable, and less error-prone. The loop works, but sum() does the same thing in one line.
### Improvement 3: Improve Empty List Handling
* Change: Return None instead of 0 for empty lists
* Why: Returning 0 might be misleading—is zero really the average of nothing? Returning None makes the caller explicitly check for empty cases.

## Review the response and check if the role influences feedback style.
> The coding mentor role transformed feedback from a simple code review into a teaching moment. 
**Key influences:**
* Psychological safety – Learner feels supported, not judged
* Principle-based teaching – Focus on why, not just what
* Growth mindset cultivation – Mistakes framed as learning opportunities
* Relationship building – Mentor positions as ally, not auditor.
