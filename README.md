
# Job Application Answer Generator

A reusable AI skill that generates natural, personalized and accurate answers to job application questions using a candidate's resume and the target job description.

## What does it do?

The Job Application Answer Generator helps candidates prepare answers for job applications and recruiter questions.

It can:
- Analyze a candidate's resume and identify relevant skills.
- Understand job descriptions and role requirements.
- Generate answers tailored to specific application questions.
- Describe projects and internship experience naturally.
- Keep answers concise and professional.
- Avoid fabricated achievements, skills or experience.

## Example

### Input

**Candidate Background:**
- Computer Science graduate.
- Frontend development internship at Urban Ladder.
- Experience with React, Vue.js, JavaScript, Python and FastAPI.
- Built an academic hospital management and length-of-stay prediction project.
- Experience working with REST APIs.

**Job Description:**

Software Engineer Intern

Requirements:
- Python programming
- REST APIs
- Problem-solving
- Team collaboration

**Application Question:**

Why should we hire you for this position?

### Example Output

I have a Computer Science background with practical experience in frontend development and working with APIs. During my internship at Urban Ladder, I worked with Vue.js, React and JavaScript, gaining experience in developing features and integrating backend data. I also worked on an academic hospital management project using Python, FastAPI, React and MongoDB. These experiences have helped me develop problem-solving skills and understand how different parts of an application work together. I am willing to learn new technologies and contribute to the engineering team.

## Installation

### Claude Code

1. Download or clone this repository.
2. Copy the `job-application-answer` skill folder into your Claude Code skills directory.
3. Restart Claude Code if necessary.
4. Start using the skill with:

`/job-application-answer`

## Project Structure

```text
job-application-answer/
├── job-application-answer/
│   └── SKILL.md
├── README.md
└── TEST-CASES.md
```

## Testing

The skill is tested using different job application questions, project descriptions and missing-information scenarios.

See [TEST-CASES.md](TEST-CASES.md) for the test inputs and evaluation criteria.

## Goals

- Generate accurate and relevant answers.
- Maintain a natural writing style.
- Adapt answers to different job roles.
- Make the skill reusable across AI tools.
