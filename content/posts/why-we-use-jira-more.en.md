---
title: "Will AI Agents Kill SaaS? Why Our Team Uses Jira More"
date: 2026-12-13T00:00:00+09:00
draft: false
tags: ["ai-agent", "jira", "saas", "engineering-culture"]
description: "Working with AI agents has reduced the effort of documenting work in Jira while increasing the value of the knowledge captured. Drawing on our team’s experience, we rethink the role of SaaS in an era where AI agents are also users."
cover:
  image: "/images/why-we-use-jira-more-cover.png"
  alt: "A team of people and AI agents working at a glowing Jira board while app towers collapse around them"
  relative: false
---

In early 2026, the software industry started talking about the **SaaSpocalypse**. The word combines SaaS and apocalypse, and it came from a fear that if AI agents could do people's work, the SaaS tools people used would no longer be needed. Software stocks fell sharply, and Atlassian, the company behind Jira, [lost 36% in February alone](https://www.nasdaq.com/articles/why-atlassian-stock-fell-36-february).

That same year, our data engineering team, which had started doing much more of its work with AI agents, ended up using Jira more than ever.

| Period | Issues created per month | Comments per month | Description length (median) |
|------|---------:|---------:|---------:|
| Jan–Dec 2024 | 29 | 17 | 76 chars |
| Jan–Dec 2025 | 29 | 17 | 160 chars |
| Jan–Jun 2026 | 32 | 32 | 608 chars |
| Jul–Nov 2026 | 165 | 402 | 1,393 chars |

*Counted from the single Jira project our team uses. Comments include only those added during the same period to issues created in that period. In July, we reorganized Jira’s structure and workflows and made recording and managing work in Jira a team rule. The team also grew during the year, so the increase in usage reflects changes in how we work and team size as well as AI making documentation easier. Description lengths are character counts of Korean text.*

It started with AI taking over much of the effort of recording and managing work.

---

## 1. Why Jira Was Hard to Keep Up With

Honestly, before we started working with AI, Jira felt like a tool that was good in theory but too idealistic to use properly in practice. Creating a ticket for every task, recording progress along the way, and moving the status when it was done were each a chore separate from the work itself, and they were the first things to slip when we got busy. In fact, one in four issues our team created in Jira in 2025 had an empty description.

This burden was not unique to our team. A [study interviewing 26 practitioners](https://ediss.sub.uni-hamburg.de/bitstream/ediss/11664/1/2025-05-14%20Lloyd%20PhD%20Thesis%20-%20PDF%20Version.pdf#page=60) who used issue tracking tools such as Jira also found that complex processes and administrative overhead made it difficult to consistently create and update issues.

Now I leave Jira records as I work with Claude Code. I connected Claude Code to Jira through [mcp-atlassian](https://github.com/sooperset/mcp-atlassian), an open-source MCP server, and wrote in its instruction file that it should create a ticket when work starts, record decisions and results as it goes, and summarize the verification and mark the ticket done at the end. When I explain what I want to do and why, that becomes the ticket, and the decisions and verification results from the work end up on the same ticket. The effort of writing up my work in Jira separately has dropped dramatically.

In the first half of 2026, compared with 2025, average monthly issue creation stayed similar at 32 versus 29. But monthly comments rose from 17 to 32, and the median description length grew from 160 to 608 characters. With AI reducing the effort of keeping records, we could document more information across a similar number of issues.

{{< theme-diagram light="/images/jira-claude-workflow-light.svg" dark="/images/jira-claude-workflow.svg" alt="Flow of working with Claude Code and recording issues, results and verification in Jira through MCP" >}}

*While working with Claude Code, the ticket, results and verification are recorded in Jira through MCP. This is a conceptual diagram of the workflow, not an actual screen.*

In July, we reorganized Jira’s structure and workflows and made recording and managing work in Jira a team rule. In the past, rules like that would have fizzled out within a few weeks. But working with AI reduced the burden of writing and updating records, making the rule much easier to follow consistently.

These days I often go a whole day without opening Jira. Yet because the process and results are recorded while I work with the agent, more ends up in Jira than before.

---

## 2. Everyone Works with AI, but the Work Is Still Shared

Each of us works with a coding agent such as Claude Code or Codex, and we also share an operations agent that responds to alerts in Slack. AI has increased how much each of us can get done, but our work is not independent. Sometimes I need a colleague to finish their work before I can proceed, and changes I make can affect a system someone else operates. Even when each of us works with AI, we still need to keep track of one another’s progress and share what has changed.

Our agents cannot see one another’s conversations, and records in personal workspaces are not shared automatically. The progress and decisions we need for collaboration therefore have to be recorded somewhere the team can access. For us, the Jira we already used filled that role.

Using Jira consistently made it easier to follow the team’s work. More often, we could check tickets to see who was working on what, how far they had got, and what remained. When one task depended on another, we could read the related ticket, check its progress, and prepare the next steps accordingly.

Looking at Jira and Git together also helped us understand changes. Commits and PRs show what changed in the code, while tickets explain why the work started, what decisions were made along the way, and what was verified. Reading both made it easier to understand not only what changed, but why it changed and how thoroughly it had been checked. It also helped us retrace decisions when revisiting work weeks later. Our operations agent likewise looks through related tickets and PRs during incident investigations to check for recent changes to the same system.

What we recorded in tickets changed too. We used to get away with short tickets because colleagues already shared the background, and anything missing could be filled in through conversation. Now we try to record that background and our reasoning so that another person or agent can understand the work later. Our ticket template covers why the work is needed and when it counts as done, what exactly changes, and how it will be verified. For work that affects production or data, it also covers the scope of impact and risk, the deployment and rollback plan, and the metrics or data to check after the change.

The median ticket description grew from 160 characters in 2025 to 1,393 characters in July–November 2026. Background and reasoning that once stayed in conversations began to become part of the work record.

{{< theme-diagram light="/images/jira-shared-work-context-light.svg" dark="/images/jira-shared-work-context.svg" alt="Comparison of context isolated in each workspace and people and agents sharing work status, decisions, history and verification through Jira" >}}

*Context left in each person's workspace is shared as work records in Jira. We don't share entire personal sessions or memory, only the progress, decisions and verification results needed to work together.*

Even with each of us working with AI, collaboration still required us to share progress and the reasons behind changes. AI reduced the effort of keeping those records, and both colleagues and agents began using them. For our team, Jira became a shared record where people and agents could understand one another’s work.

---

## 3. Which Software Will Survive in the Age of AI?

I wondered whether other teams were seeing something similar. Looking into it, I found that Atlassian's own customer usage data also showed more use through agents.

In its [Q1 FY2027 shareholder letter](https://www.atlassian.com/blog/announcements/shareholder-letter-q1fy27), Atlassian said its MCP server now handles more than 15 million calls a day, 15 times as many as in March 2026. Those calls aren't limited to Jira, but the letter says coding agents such as Claude Code, Codex and Cursor are using it to create Jira issues and update their statuses. It also reported that after users start using the MCP server, they create 50% more in Jira and 75% more in Confluence on average.

These numbers alone don't prove that the increase is all due to AI. Still, the idea that agents leave more records and work through existing tools matched what our team had experienced.

On the [earnings call](https://www.fool.com/earnings/call-transcripts/2026/11/06/atlassian-team-q1-2027-earnings-call-transcript/) that same month, an analyst asked whether agents making collaboration easier would reduce the need for tools like Jira. CEO Mike Cannon-Brookes answered the opposite: as agents increase the amount of work, more coordination is needed. If you're doing ten times as much work, you have to understand that much more about how the work fits together and where it stands. Of course, that's what you'd expect from the CEO of the company selling Jira. Still, I agreed with it, because working with AI has meant more work in parallel, more work overall, and more to keep track of.

I found a similar concern in a [post](https://www.atlassian.com/blog/ai-at-work/scaling-the-ai-sdlc-at-atlassian) where Atlassian described its own internal experience. The lesson from 6,000 engineers and more than a million agent sessions was that making individuals faster and changing how a whole organization works are different problems. Because tools and agents were disconnected, they had to keep re-explaining the purpose of the work and design decisions, and they also had to sort out how work is handed off between people and agents. One sentence from that post stood out:

> "The agent is interchangeable. The system of record and the context underneath it are not."

For our team, the change was less about Jira’s features than how we used it. We made recording and managing work in Jira a team rule, and AI reduced the effort of following that rule consistently. The resulting records helped us follow the team’s progress and connect changes in Git to the background of the work.

Those records gained new readers too. Agents now read and use the tickets and change histories left by colleagues. We open Jira less often, but the records inside it are used more often in the work of both people and agents.

I don’t know whether Jira will keep playing this role. Another tool might take it on. But in our experience, AI can do more than replace existing software: it can also help us make better use of tools we had not been using to their full potential.

When thinking about the future of SaaS, asking only whether people will keep using a tool may not be enough. We also need to consider whether agents need that software to carry out their work. The way software is used may change, but that does not mean the problems it has been solving disappear.

---

**Related posts**

- [OpenClaw for AIOps](/en/posts/aiops-with-openclaw/) — how we introduced and run the operations agent that shares these Jira records
- [Do Document Links Help AI Find What It Needs?](/en/posts/does-linking-knowledge-help-ai/) — an experiment on the team knowledge base our agents use
