# Data Analyst Interview Coach

A Claude skill that helps you prepare for mid-level data analyst interviews. Each session explains one concept, asks you one question, waits for your answer, and then gives specific feedback.

It covers four areas: SQL, Python and pandas, Excel and Power BI, and case and data problems.

## What you get

- **Concept explanations** in plain language, with one example each.
- **One question at a time**, with sample tables or DataFrames where needed.
- **Specific feedback** on your answer: what is right, what is missing, and what a strong answer adds.
- **Mock interviews** on request, scored at the end by topic.

Behavioural and HR questions are not covered.

## Requirements

- Claude with skills enabled.
- Optional: a SQL tool or Python with pandas installed, if you want to run the examples yourself.

```bash
pip install pandas  # install pandas to run the Python examples
```

## Installing the skill

1. Download `SKILL.md` and keep it in a folder named `data-analyst-interview-coach`.
2. Add the folder as a skill in your Claude settings, or upload it where your team manages skills.
3. Start a new chat, so the skill is loaded.

## Using the skill

- To start a session on one topic: "Coach me on SQL joins."
- For a full mock interview: "Run a mock interview with five questions."
- For a case problem: "Give me a case study on customer churn."

Answer the question in your own words before asking for the model answer. The feedback is more useful when you try first.

## Suggested order

Start with SQL, since most analyst interviews include it. Then move to pandas, Excel and Power BI, and finish with case problems, which combine everything.

## Limits

- The sample data is fictional, so the examples are for practice, not real analysis.
- The questions target mid-level roles. If you are at an earlier stage, ask for simpler questions and the coach will adjust.
- The coach does not know the requirements of a specific company, so check a job description for the tools it asks for.

## Feedback

If a question is unclear, a model answer is wrong, or the feedback is not useful, say so in the chat and ask for a corrected version.
