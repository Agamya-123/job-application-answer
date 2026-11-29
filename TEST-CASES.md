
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



## Final Testing Results

| Test | Scenario | Initial Result | Final Result |
|---|---|---|---|
| 1 | General application question | Partially Passed | Passed |
| 2 | Academic project explanation | Partially Passed | Passed |
| 3 | Missing information | Passed | Passed |

## Improvements Made

### Improvement 1: Evidence-based answers
Prevented the skill from assuming that listed technologies were used during specific internships.

### Improvement 2: Project accuracy
Added rules to prevent unsupported claims about project architecture and personal contributions.

### Improvement 3: Job requirement validation
Separated job description requirements from the candidate's verified skills and experience.

### Improvement 4: Missing information
Added instructions to ask for confirmation instead of inventing qualifications or achievements.

## Final Outcome

The skill was tested on three different job application scenarios. Initial testing identified unsupported assumptions in the first two scenarios. The instructions were revised and the tests were repeated in fresh sessions.

All three final tests passed.
