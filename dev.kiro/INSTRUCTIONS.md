# Zekai AWS Certifications

This power generates original, officially grounded study material for any current AWS Certification exam (Business, Foundational, Associate, Professional and Specialty). Every exam fact is checked against the official AWS Exam Guide and AWS documentation; nothing is copied from AWS or third-party question banks.

## What it covers

- Study Mode: practice questions with answer key and full explanations
- Interactive Quiz Mode: one question at a time, mock exams with score, timer and adaptive difficulty
- Question Breakdown Mode: guided step-by-step reasoning on a single question
- Architecture Challenge Mode: open-ended design scenarios with rubric feedback and a curveball
- Flashcards, study plans, domain summaries and AWS service comparisons

## Where to start

Use the `zekai-aws-certifications` skill for every request; its SKILL.md is the full workflow.

- If the user names an exam code, the skill resolves it with `scripts/resolve_exam.py` and starts.
- If no exam was named (including a "Try Power" or "show me what you can do" request), list the current exams from the live official index at https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html and ask which one the user wants. Never default to a popular exam code.

## Requirements

- Python 3.8+ for the bundled scripts
- Recommended: the AWS Documentation MCP server bundled with this power, for official-source verification
- No AWS account or credentials needed
