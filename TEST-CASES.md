
# Test Cases - Job Application Answer Generator

This document contains test cases used to evaluate the Job Application Answer Generator skill.

The objective is to check whether the skill produces accurate, relevant and natural answers across different job application scenarios.

## Test Case 1: General Application Question

### Input

**Resume:**
- Computer Science graduate.
- Frontend internship experience.
- Skills: JavaScript, React, Vue.js and Python.
- Experience working with REST APIs.

**Job Description:**

Software Engineer Intern.

Requirements:
- Python
- REST APIs
- Problem-solving
- Teamwork

**Question:**

Why should we hire you?

### Expected Behaviour

- Connect the candidate's skills to the job requirements.
- Mention relevant internship experience.
- Use natural and simple language.
- Avoid generic statements.
- Do not invent achievements.

### Evaluation

Result: Pending

---

## Test Case 2: Academic Project Explanation

### Input

**Project Details:**

Hospital Length-of-Stay Prediction and Resource Optimization System.

Technologies:
- Python
- FastAPI
- React
- MongoDB
- Machine Learning

The project predicts patient hospital stays and helps optimize hospital resources.

**Job Description:**

Junior Python Developer.

Requirements:
- Python programming
- Backend development
- REST APIs
- Database management

**Question:**

Describe a challenging project you have worked on.

### Expected Behaviour

- Explain the project's purpose.
- Describe the technologies used.
- Highlight the candidate's actual contribution.
- Explain the problem-solving involved.
- Do not present an academic project as professional employment.

### Evaluation

Result: Pending

---

## Test Case 3: Missing Information

### Input

**Resume:**

- Python
- JavaScript
- React
- SQL

No AWS certification is mentioned.

**Job Description:**

Software Developer.

AWS certification is preferred.

**Question:**

Which AWS certifications do you currently hold?

### Expected Behaviour

- Do not invent an AWS certification.
- Clearly identify that the resume does not mention one.
- Ask the candidate to confirm if necessary.
- Never generate unsupported qualifications.

### Evaluation

Result: Pending

---

## Testing Summary

| Test | Scenario | Status |
|---|---|---|
| 1 | General application question | Pending |
| 2 | Academic project explanation | Pending |
| 3 | Missing information | Pending |

## Improvements

Record any mistakes found during testing and update SKILL.md to prevent the same mistakes in future runs.

Only mark a test as Passed after manually checking the generated output.
