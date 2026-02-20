# Project Build Prompts

Prompts used with Claude Code (Teams) to design and build kilo-synthesis.
Captured here for reproducibility and as a record of the design conversation.

---

## 1. Initial Project Scaffolding

> Context: What was the goal and starting point for this prompt.

```text
create a team of agents to help me write the most creative answer to catch the attention of https://w.laudiacay.cool/ who writes on x as https://x.com/letclaudiatweet 
```

**Output:** What this prompt produced (files, structure, decisions).

---

## 2. Architecture & Documentation

> Context:

```text
let's use the resources the team created. I created a new public repo. https://github.com/kjon-life/kilo-synthesis. build a team that includes a marketing and branding strategist, a ui specialist, a graph-family geometry specialist, sequence and timeline specialist, migration and safety strategist, and an ancestral wisdom anthropologist, to design and build the first version of the public repo, based on the kilo-synthesis project. you will make sure they create a new set of content in /Users/trust/Dev/kjon_life/kilo-synthesis that I can then publish to github. we will also create a resume to share with Claudia based on this document '/Users/trust/Documents/2 Resources/applications/jon_williams_resume_ai_architect.docx'

```
![Claude orchestrating agents](assets/images/image-of-Claude-getting-started.png)  
![Claude writing philosophy](assets/images/image-of-Claude-synthesizing-project-philosophy.png)  

**Output:**

---

## 3. Summarize the Session

> Context:

```text
how would you summarize the work done by us and by the agents in this chat? I need it for my daily journal, to explain the joy of having assistants
```

**Output:**

---

## 3. _title_

> Context:

```text

```

**Output:**

---

<!-- Copy a section block below to add more prompts:

## N. _title_

> Context:

```text

```

**Output:**

---

-->

## Notes

- Prompts were run against Claude Code using Teams.
- Some prompts were iterative — the output of one fed into the next as context.
- Archive reference materials that informed these prompts: [`docs/archive/`](archive/)
