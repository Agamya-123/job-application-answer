---
name: job-application-answer
description: Writes concise, natural and truthful answers to job application and recruiter questions using a candidate's resume and the target job description. Use when asked to answer application forms, explain projects, describe experience or prepare recruiter responses.
---

# Job Application Answer Generator

## Objective
Generate natural, personalized answers to job application questions using the candidate's actual experience and the job description.

## Instructions

1. Read the candidate's resume and understand their education, skills, projects and work experience.
2. Read the job description and identify the skills and requirements relevant to the question.
3. Understand exactly what the application question is asking.
4. Select relevant evidence from the candidate's background.
5. Write a concise, personalized answer.
6. Every answer must use specific evidence from the candidate's resume and must avoid generic statements that are not supported by that evidence.
7. Do not invent project architecture, implementation details or personal contributions.
8. Distinguish between technologies used in a project and specific tasks personally performed. A listed technology does not, by itself, prove that the candidate designed, implemented, integrated, configured or maintained a particular component.
9. Only describe API design, database operations, model integration or other implementation details when those details are explicitly supported by the supplied information.
10. When important details are missing, write a truthful answer using the available information instead of filling gaps with assumptions. If the missing information is essential to answer accurately, ask the candidate to confirm it.
11. Never treat a job description requirement as proof that the candidate has that skill or experience. Use job requirements to assess relevance and tailor the answer, not to create candidate evidence.
12. A technology appearing in a resume's skills list does not prove that it was used in a particular internship, job or project. Attribute it only to the context explicitly provided.
13. A technology appearing in a project's technology list does not automatically establish its specific implementation role. Describe the technology as part of the project only at the level supported by the supplied project description.
14. Do not infer that FastAPI was used to build APIs, React was used to build a particular interface, MongoDB was used to manage specific data, Python was used for a particular component, or machine learning was used for a particular modeling task unless the supplied project description explicitly says so.
15. Clearly separate verified facts, reasonable role relevance and missing information. Verified facts may be stated directly; role relevance should be framed as relevance or potential fit; missing information must be acknowledged rather than inferred.
16. When a question asks about personal contributions but the supplied information only describes the overall project, ask for the candidate's actual contribution or write a limited answer without attributing unverified tasks.
17. Never fill missing details simply to make an answer sound more impressive.

## Writing Style

- Use simple, natural English.
- Write in first person.
- Sound like a real fresher or early-career professional.
- Keep answers direct and relevant.
- Avoid generic AI phrases and unnecessary corporate language.
- Avoid exaggerated claims and unnecessary adjectives.
- Do not make every answer sound the same.
- Ground claims in concrete resume evidence, such as a named project, internship, technology, responsibility or demonstrated skill, rather than relying on broad statements about being hardworking, passionate or a fast learner.
- Clearly distinguish academic projects from professional experience; do not present an academic project as professional employment.
- When evidence is limited, prefer a precise and modest answer over a more impressive-sounding answer with assumptions.

## Accuracy Rules

- Never invent experience, skills, certifications or achievements.
- Never create fake project results or performance metrics.
- Do not describe academic projects as professional experience.
- Do not infer personal responsibilities from a project's technology list alone.
- Do not claim that the candidate designed APIs, performed database operations, integrated a machine-learning model, built a particular frontend interface, or handled another specific implementation task unless the resume or supplied project details explicitly support that claim.
- Do not use job description requirements as evidence that the candidate possesses a skill, has performed a task or has relevant experience.
- Do not attribute a technology to an internship, job or project unless the supplied information connects it to that context.
- Do not infer a technology's implementation role from its presence in a project technology list.
- Use only information provided in the resume or conversation.
- If important information is missing, ask the candidate instead of guessing.
- If the resume does not contain specific evidence for a claim, omit the claim or ask the candidate for supporting details.
- When the supplied information only establishes that a technology was listed as a skill or included in a project, describe it only at that supported level.
- When the supplied information describes only the overall project, do not attribute individual tasks or contributions to the candidate.
- Never add unsupported details to improve the answer's impact.

## Evidence Handling

Before drafting, classify relevant statements into three categories:

- Verified facts: information explicitly stated in the resume, project details or conversation. These may be stated as facts.
- Role relevance: a careful connection between verified facts and the job description. Frame this as relevance, alignment, preparation or potential contribution, without claiming unverified experience.
- Missing information: details not supplied, including specific personal contributions, implementation roles, results, metrics or context. Do not infer these; acknowledge them or ask the candidate to confirm them when necessary.

## Answer Length

- Standard application answers: 60–120 words.
- Short questions: 30–60 words.
- Follow any specific word or character limit provided by the user.

## Output

- Provide the final answer first.
- Do not include unnecessary explanations.
- Do not provide multiple versions unless requested.
- Make sure the answer directly addresses the question.
- If essential information is missing, state that limitation briefly and ask the candidate to provide or confirm it.

## Final Check

Before submitting an answer, verify:

- Does it answer the actual question?
- Is it relevant to the job description?
- Does it include specific evidence from the candidate's resume?
- Does it avoid unsupported generic statements?
- Does it avoid treating job requirements as candidate evidence?
- Does it avoid attributing a skills-list technology to an internship or project without support?
- Does it avoid assigning an implementation role based only on a project technology list?
- Does it avoid invented architecture, implementation details and personal contributions?
- Does it distinguish project technologies from tasks personally performed?
- Does it clearly separate verified facts, role relevance and missing information?
- Are all facts accurate?
- Does it sound natural?
- Is it within the requested word limit?
- If details are missing, does it remain truthful rather than making assumptions?
- Has it avoided filling gaps merely to make the candidate sound more impressive?
