---
title: "Will AI Agents Kill SaaS? Why Our Team Uses Jira More"
date: 2026-12-13T00:00:00+09:00
draft: false
tags: ["ai-agent", "jira", "saas", "engineering-culture"]
description: "AI agents are changing how teams use SaaS. Our engineering team's experience with Jira shows how AI can reduce documentation friction and make shared knowledge more valuable."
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

*Counted from the single Jira project our team uses. Comments include only those added during the same period to issues created in that period. We reorganized how the team uses Jira in July, and the team also grew during the year, so not all of the increase comes from AI. Description lengths are character counts of Korean text.*

It started with AI taking over much of the effort of recording and managing work.

---

## 1. Why Jira Was Hard to Keep Up With

Honestly, before we started working with AI, Jira felt like a tool that was good in theory but too idealistic to use properly in practice. Creating a ticket for every task, recording progress along the way, and moving the status when it was done were each a chore separate from the work itself, and they were the first things to slip when we got busy. In fact, one in four issues our team created in Jira in 2025 had an empty description.

Now I leave Jira records as I work with Claude Code. I connected Claude Code to Jira through [mcp-atlassian](https://github.com/sooperset/mcp-atlassian), an open-source MCP server, and wrote in its instruction file that it should create a ticket when work starts, record decisions and results as it goes, and summarize the verification and mark the ticket done at the end. When I explain what I want to do and why, that becomes the ticket, and the decisions and verification results from the work end up on the same ticket. The effort of writing up my work in Jira separately has dropped dramatically.

{{< theme-diagram light="/images/jira-claude-workflow-light.svg" dark="/images/jira-claude-workflow.svg" alt="Flow of working with Claude Code and recording issues, results and verification in Jira through MCP" >}}

*While working with Claude Code, the ticket, results and verification are recorded in Jira through MCP. This is a conceptual diagram of the workflow, not an actual screen.*

Once recording became less of a burden, we were able to get the whole team using Jira the same way in July. In the past, rules like that would have fizzled out within a few weeks.

There used to be one more task after finishing the work: writing it up in Jira. Now the process and results are recorded while I work with the agent. These days I often go a whole day without opening Jira, yet more ends up in Jira than before. A way of working we always thought was right but found hard to keep up is now something we can actually sustain.

---

## 2. Everyone Works with AI, but the Work Is Still Shared

Each of us works with a coding agent such as Claude Code or Codex, and we also share an operations agent that responds to alerts in Slack.

To pick up where you left off in the next session with an agent, you need to record what you did and how far you got. I keep daily logs and a progress file in my personal workspace, and the agent reads them at the start of each session. For work I do on my own, keeping records in my own workspace is enough to carry it forward.

Things change when you work together. Each person's agent can't see anyone else's sessions, and what I record in my workspace isn't automatically shared with colleagues or other agents. Even if everyone is making good progress, when those records live only in each person's space, it's hard for the team to know who changed what and how far things have gone.

Jira filled that gap. A tool we already used for collaboration between people became the place where context is shared between agents too. If part of my work depends on a colleague's work finishing first, my agent can read the related ticket to see how far it has progressed and what's left. The operations agent checks tickets for recent changes to a system while investigating an incident. What each of us records becomes the context others, people and agents alike, need to move the next piece of work forward.

{{< theme-diagram light="/images/jira-shared-work-context-light.svg" dark="/images/jira-shared-work-context.svg" alt="Comparison of context isolated in each workspace and people and agents sharing work status, decisions, history and verification through Jira" >}}

*Context left in each person's workspace is shared as work records in Jira. We don't share entire personal sessions or memory, only the progress, decisions and verification results needed to work together.*

That also changed what goes into a ticket. We used to get away with short tickets because colleagues already shared the background, and anything missing could be filled in through conversation. Now we write down that background too, so that other people and agents can read the ticket and continue the work. Our ticket template covers why the work is needed and when it counts as done, what exactly changes, and how it will be verified. For work that affects production or data, it also covers the scope of impact and risk, the deployment and rollback plan, and the metrics or data to check after the change.

The median ticket description grew from 160 characters in 2025 to 1,393 characters in July–November 2026. Context we used to fill in by talking is now written down. Tickets written that way turned out to be just as useful to anyone revisiting the work weeks later.

As AI took over the effort of recording, records piled up, and other people and agents are now putting those records to use. A tool people used to manage their work is now also used by agents to understand and continue each other's work.

---

## 3. Which Software Will Survive in the Age of AI?

I wondered whether other teams were seeing something similar. Looking into it, I found that Atlassian's own customer usage data also showed more use through agents.

In its [Q1 FY2027 shareholder letter](https://www.atlassian.com/blog/announcements/shareholder-letter-q1fy27), Atlassian said its MCP server now handles more than 15 million calls a day, 15 times as many as in March of the same year. Those calls aren't limited to Jira, but the letter says coding agents such as Claude Code, Codex and Cursor are using it to create Jira issues and update their statuses. It also reported that after users start using the MCP server, they create 50% more in Jira and 75% more in Confluence on average.

These numbers alone don't prove that the increase is all due to AI. Still, the idea that agents leave more records and work through existing tools matched what our team had experienced.

On the [earnings call](https://www.fool.com/earnings/call-transcripts/2026/11/06/atlassian-team-q1-2027-earnings-call-transcript/) that same month, an analyst asked whether agents making collaboration easier would reduce the need for tools like Jira. CEO Mike Cannon-Brookes answered the opposite: as agents increase the amount of work, more coordination is needed. If you're doing ten times as much work, you have to understand that much more about how the work fits together and where it stands. Of course, that's what you'd expect from the CEO of the company selling Jira. Still, I agreed with it, because working with AI has meant more work in parallel, more work overall, and more to keep track of.

I found a similar concern in a [post](https://www.atlassian.com/blog/ai-at-work/scaling-the-ai-sdlc-at-atlassian) where Atlassian described its own internal experience. The lesson from 6,000 engineers and more than a million agent sessions was that making individuals faster and changing how a whole organization works are different problems. Because tools and agents were disconnected, they had to keep re-explaining the purpose of the work and design decisions, and they also had to sort out how work is handed off between people and agents. One sentence from that post stood out:

> "The agent is interchangeable. The system of record and the context underneath it are not."

Jira was originally a tool for people to record and share what they were working on. Working with AI has made recording less of a burden, while the number of people and agents who need those records has grown. That seems to be why our team ended up using Jira more.

I don't know whether Jira will keep playing that role. Another tool such as GitHub Issues or Linear might take it on. But the more people and agents work together, the more important it will be to have one place where the state and history of the work are kept and can be checked together.

Talk of AI replacing SaaS mostly focuses on agents doing what people used to do with software. But agents use software to do their work too. For our team, the Jira we already had became one of those tools.

So when thinking about the future of SaaS, asking only whether people will keep using a tool may not be enough. Whether agents will keep needing it may become a new measure.

---

**Related posts**

- [OpenClaw for AIOps](/en/posts/aiops-with-openclaw/) — how we introduced and run the operations agent that shares these Jira records
- [Do Document Links Help AI Find What It Needs?](/en/posts/does-linking-knowledge-help-ai/) — an experiment on the team knowledge base our agents use
