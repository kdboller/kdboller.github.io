---
title: "Weekly Review: A Feedback Loop for AI Coding Agents"
date: 2026-11-25
description: "A weekly review where Claude (Opus 5.5) reads the last two weeks of agent sessions and GitHub activity across my projects, identifies what went wrong and why, and evaluates whether prior fixes held."
link: ""
linkedin: ""
post: ""
image: "/assets/projects/weekly-review-hero.png"
imagePosition: "top"   # card crop: show the headline
tags: ["AI", "Claude Code", "Compound Engineering", "Agent Evaluation", "Second Brain"]
---

AI agents will continue to repeat mistakes unless something systematic enables them to learn. This is the weekly review I run from my [Second Brain](/projects/second-brain-ai-compiler/), across my projects, to identify those mistakes, fix the cause at the source, and follow up to ensure the fixes worked.

**Evidence:** Claude reads my messages to the agents, GitHub activity, and logs from automated checks. It looks most critically at the moments I had to step in.

**Findings:** A problem only makes the report if it recurred or cost me rework or time, has an identifiable cause, and has a fix that would change behavior.

**Hand-offs:** Each fix becomes a short message for the agent that owns that project. I approve every hand-off and pass it to the relevant agent to act on.

**Follow-up:** Future reviews evaluate whether each fix held. One approval check was added, then narrowed, then removed, because its blocking did more harm than good. Another review found safety checks that had been silently failing to run. After the fix, that error stopped.

**Each review now grades me, too:** It scores my prompting, delegation, and verification, and I can push back on or acknowledge the feedback.

**What changed:** Agents move fast, and this process lets me treat quality as something to measure. On one core project, a review led to a redesigned monthly data release. The first run of the new, mostly automated workflow went from data load to live in about 90 minutes, down from about 4.5 hours with repeated manual uploads.

**Inspiration:** The review combines two ideas: learning from agent corrections, from [Beacon](https://github.com/Asymptote-Labs/agent-beacon), and a weekly look across sessions and repos, from Arielle Shipper's [Your AI Agents Can Multitask. Can You?](https://every.to/p/your-ai-agents-can-multitask-can-you) Grading my own habits comes from her workshop, covered in Every's [Why Your AI Skills Don't Scale](https://every.to/context-window/why-your-ai-skills-don-t-scale). What I added is the follow-up: each review checks whether the last one's fixes held and carries over any action items that weren't addressed.
