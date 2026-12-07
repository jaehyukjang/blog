---
title: "OpenClaw for AIOps: Lessons from Running AI Agents in Production"
date: 2026-12-06T00:00:00+09:00
draft: false
tags: ["ai-agent", "openclaw", "aiops", "data-engineering"]
description: "How we adopted and operated OpenClaw for AIOps in a data engineering team, covering AI agent extensibility, security, production challenges, and lessons learned."
cover:
  image: "/images/aiops-with-openclaw-cover.png"
  alt: "AI operations agent working inside a glass-walled room"
  relative: false
---

When we started introducing an AI operations agent, our data engineering team had four people handling both development and operations for the entire data platform. As the number of systems grew, so did the time we spent checking the same places in the same order every time an alert fired, and then checking again to confirm that things had actually recovered. We wanted to hand some of that repetitive checking to an AI agent.

Since February 2026, we have been running our team's operations agent on [OpenClaw](https://github.com/openclaw/openclaw), an open-source agent framework. The agent handles first response to alerts in Slack, answers questions from teammates, opens pull requests with code changes, and checks the state of systems after an action has been taken.

![OpenClaw official banner](/images/openclaw-official-banner.png)

*[Official OpenClaw image](https://github.com/openclaw/openclaw)*

For a small team, building and maintaining the agent's foundation ourselves did not make sense. Instead, we decided to **build on an open-source framework and focus on the knowledge and tools our platform needed**. OpenClaw reduced the development burden of Slack integration and session management. This post covers why we made that choice, what we added on top, how we adopted and now control a framework with known security issues, and what we learned running it in production.

---

## 1. Why OpenClaw

### What we learned by building it ourselves

We first built a Slack bot ourselves. Receiving a message, passing it to an LLM, and posting the answer back to Slack was not hard. The trouble came next. The bot had to keep conversational context per thread, handle requests from several people at once, and resume its work after a restart. Sometimes it replied that it had modified a file when the file had not actually changed. We also needed a safe environment to run tools in and a scheduler to run jobs at set times.

Managing conversations and sessions and running tools are foundations that many AI agents need in common. Rather than building and maintaining that foundation ourselves, we decided to focus on giving the agent **knowledge of our platform and the tools to work with it**.

OpenClaw already had Slack integration, session management, command execution in a sandbox, and a cron scheduler. These were exactly the features we had needed while building our own bot.

We first came across OpenClaw in late January 2026, when it was still called Clawdbot and had just started drawing attention. Rather than developing these features ourselves, we thought it would be better to use something that was already well built.

### How fast the framework moved

What we liked most in practice was that **whenever we thought "it would be nice to have this," the feature either already existed or showed up in a release soon after**. We started on v2026.2.9 and upgraded six times, up to v2026.10.5. Along the way, new features addressed problems we had run into in operation, which reduced what we had to build or patch ourselves.

| Problem or need we ran into | Related releases | Feature added or improved |
|-----------------------------|------------------|---------------------------|
| The model returned empty responses, so replies went missing | Gradually from v2026.4.14, through v2026.10.5 | Retrying empty turns and notices for incomplete turns |
| Restarting the gateway cut off conversations | v2026.9.2 – v2026.10.5 | Conversation recovery after restart |
| Plugins needed somewhere to persist state | v2026.4.29 | SQLite state store |
| We needed human approval for command execution in Slack | v2026.3.31 | Slack-native approval flow |

When we built our follow-up tracking plugin, we used the state store the framework provides. That meant we did not have to implement saving tracking state and reloading it after a restart ourselves.

Getting the features we needed did not solve every operational problem. Section 4 covers what went wrong as we configured and ran the agent in our environment.

---

## 2. Building the Operations Agent on OpenClaw

{{< theme-diagram light="/images/openclaw-aiops-components-vector.png" alt="Diagram showing the relationship between Slack, OpenClaw's built-in features, team-specific extensions, and the data platform" >}}

*A conceptual diagram of OpenClaw's built-in features and our team-specific extensions. The lines show relationships between components, not message flow or execution boundaries.*

### Built-in features

These are the OpenClaw features we use:

- Slack channel integration and mention-based response control
- Command execution in a sandbox container
- Session storage and conversation history
- Cron and automation
- Built-in memory
- Model retries and fallback

### What we built on the extension points

We used OpenClaw's skill and plugin structure. On top of it, we built skills for querying our platform and plugins for follow-up tracking and PII blocking, and we connected our team's data platform MCP for data queries.

**Domain skills.** These define which tools the agent uses to query our systems and in what order. We have a skill each for Prometheus and CloudWatch metrics, unified logs, Grafana, Airflow, Jenkins, Jira, and Tableau, and each skill describes what can be queried and in what order. For example, the observability skill first narrows down the failing component using metrics and only then looks at logs. Searching logs broadly from the start is expensive and makes it easy to get distracted by unrelated errors.

**Data platform MCP.** For data queries, we connected the data platform MCP that our team operates. The agent finds tables and queries data through this interface, and its access is limited to the permissions granted to the agent's dedicated account.

**Follow-up tracking plugin.** Operations do not end with the first reply. Often we have to wait for someone to take action, or for the next batch run before we can confirm the result. At first, the LLM woke up every 30 minutes to check for pending work, but most of the time there was nothing to check, and empty-response warnings piled up. So we built a plugin that registers threads to track as individual cases and revisits only the ones that are due. If there is no progress, it lengthens the check interval, and it posts to the thread only when something meaningful has changed.

**PII guard plugin.** In the channel that handles sensitive data requests, PII values and files are blocked before they reach the model. Only designated skills are available in that channel.

### Operations and deployment

**Repositories and deployment.** We keep the files needed for operation in two repositories. The OpenClaw operations repository holds the framework version and configuration, our own skills and plugins, the container setup, and deployment scripts. The workspace repository holds the agent's behavioral instructions and memory. Changes to either repository reach production through a deployment pipeline. For deployments that restart the service, we also check the startup state and whether required plugins loaded.

**Automation health monitoring.** When a scheduled job fails, we get a notification, and we separately check for jobs that were automatically disabled after repeated failures. This is how we make sure the checks the agent is responsible for have not quietly stopped.

**Backup and restore.** Every day, we back up the data needed for operation, such as the agent's sessions and plugin state, to S3. We restored a backup to a separate environment and verified the saved state.

---

## 3. Adopting and Running It Amid Security Concerns

### The context at adoption time

By early February 2026, when we adopted OpenClaw, several security issues had already been reported. It was important to look separately at malware distributed through public skills, production instances exposed to the internet, and vulnerabilities in the framework itself.

- **Malicious skills.** According to [Snyk's analysis](https://snyk.io/articles/skill-md-shell-access/), skills on ClawHub disguised as legitimate tools tricked users into running malware under the pretext of installing additional components.
- **Exposed instances.** [Bitsight's research](https://www.bitsight.com/blog/openclaw-ai-security-risks-exposed-instances) observed more than 30,000 instances exposed to the internet between January 27 and February 8. At the time, there were no complexity requirements for the passwords or tokens used for authentication, so even a single-character value was accepted.
- **Framework vulnerabilities.** According to [OpenClaw's official security advisory](https://github.com/openclaw/openclaw/security/advisories/GHSA-g8p2-7wf7-98mq), opening a crafted link could make the control UI send its authentication token to an address chosen by the attacker. The vulnerability was fixed in v2026.1.29.

We decided that, separately from the framework's security patches, we needed to limit access and execution privileges in our own environment. We set it up to restrict public skills, isolate the execution environment, and narrow the permissions granted to the agent.

{{< theme-diagram light="/images/openclaw-security-controls.png" alt="Four security controls covering network access, skills, shell isolation and permissions, with behavioral instructions distinguished from enforced permissions" >}}

*A conceptual view of complementary security controls. Nested boxes do not represent physical runtime containment.*

### No public skills

The agent can only use our own skills, managed in the team repository, and skills built into the framework. We do not use public skills from ClawHub. A skill can include scripts to run and external dependencies, not just instructions for using tools, so we limited skills to code that our team can review and manage. Adding or changing one of our own skills goes through pull request review, like any other code.

### Isolation and separation of privileges

Both the server running the agent and its control UI are reachable only from the internal network. The agent connects to Slack through Socket Mode, so the server does not need to be exposed to the internet to receive Slack messages. The agent's shell commands run in an isolated sandbox container. Skills are mounted read-only, and code changes are made on a branch in a separate workspace and submitted as pull requests.

The agent has its own roles and service accounts. It uses a dedicated read role for AWS resources and read-only accounts for Grafana, Airflow, and Jenkins. Data queries go through the data platform MCP our team operates, under the permissions granted to the agent's dedicated account. Columns classified as sensitive are excluded from what that account can query.

At first, we wrote "do not run write commands" in the skill documents. But whether that instruction was followed was up to the model. So we did not grant write permissions to the read roles and accounts, which means the system rejects any write request made with them. **Forbidding something in instructions is not the same as restricting it with permissions.** That said, not every access path available to the agent is restricted to the same degree yet, and we are still working on narrowing permissions.

### Input boundaries

In ordinary channel conversations, the agent responds only when mentioned. Automations we configured separately, such as follow-up tracking and alert handling, are the exception. We also added behavioral instructions so that the agent does not blindly follow execution requests embedded in messages, such as deleting files or printing tokens. Instructions alone cannot block execution, though, so they work together with the permission restrictions described above.

---

## 4. What Went Wrong in Production

While running the agent, we changed its configuration and how it handles failures several times. This section covers the problems we ran into and the constraints we have not yet solved.

### From six agents to one

We started with six agents. Each teammate had an agent to use like a personal remote workspace, and there were separate agents for operational alerts and for requests from other teams.

It was harder than expected. We had to configure the repositories each agent could access and keep each one behaving according to its owner's working style and preferences. Teammates were already using familiar AI tools in their own way, and it was hard to match that with a personal agent on a shared platform.

We had split the roles of handling operational alerts and handling external requests, but in practice the two agents did almost the same work.

In the end, we removed the external request agent at the end of March, and by June only the operations agent remained. We also cleaned up the agent-specific documents and switched the agent to reference the knowledge base the team shares. For our team, focusing on one agent that handles shared operational work worked better than maintaining personal agents. Looking back, we had expanded the agents' roles before the operational automation was stable.

### Cron jobs failing because of a session cap

In mid-October, five cron jobs that ran at scheduled times all failed at once. The cause was the default cap on the session store.

Each Slack thread creates a session, and these sessions were classified as user conversations and excluded from automatic cleanup. Once the protected sessions alone exceeded the default cap of 500, the sessions newly created for cron runs were cleaned up right after creation, and the jobs failed.

We raised the cap so the cron jobs run again. However, protected sessions still keep accumulating, so the same problem can recur. When and how to clean up sessions for old threads is still an open question.

### Treating a read failure as "no new replies"

After building follow-up tracking, we tested the flow where the agent continues its work once someone replies to a thread. But even after we replied, the agent did not see the reply.

The cause was that the check instructions used the Slack-specific tool's call format with the generic message tool. The generic message tool expected a `read` request, but the instructions asked for `readMessages`, which is what the Slack-specific tool uses. Reading the messages failed, yet the agent treated that as "no new replies" and lengthened the wait until the next check.

We fixed the call format and updated the instructions so that a failed read is not recorded as a completed check and is retried on the next run. After the fix, we verified that the agent saw the reply in a test thread and completed the task.

### Progress messages leaking into Slack

When a tool call failed, internal error messages such as "Exec failed" showed up in Slack as is. Looking at two weeks of session logs, this happened in 51 threads.

First, we hid the error banner through a framework setting and added instructions to explain failures in the body of the reply instead. For pull request creation, which failed repeatedly, we had the agent call a prewritten script instead of writing a new one each time.

The banner no longer appeared in the logs we checked after the change. This does not mean tool failures went away; it means we changed how failures are communicated to users.

### Execution approval does not apply inside the sandbox

We wanted to extend the agent so that routine operational actions, such as rerunning a job, are carried out after a human approves them. OpenClaw has a feature for approving command execution in Slack, and we planned to use it.

But in the version we use, that approval feature applies to command execution on the gateway or a node host, not to execution inside the sandbox. Our agent runs commands in the sandbox, so turning on the approval feature alone could not give us the flow we wanted.

We are considering either waiting for the framework to support approvals inside the sandbox or modifying the parts we need ourselves. Either way, the goal is to keep isolation in place while running only actions a human has approved.

---

## Closing

For our team of four handling both development and operations, building and maintaining an agent's foundation ourselves would have been a heavy burden. Using OpenClaw let us spend less time on common features such as conversation and session management and tool execution, and focus on building up our platform's knowledge and operating procedures. At least for our team, **building on an open-source framework and focusing our development effort on the knowledge and procedures our platform needs** worked better than maintaining a common agent foundation ourselves.

OpenClaw is [used for a wide range of purposes](https://openclaw.ai/showcase), from personal assistant tasks like email and calendar management to website development, deployment automation, and smart home control. In our experience so far, **it also works well as the foundation for an operations agent.** In production, we rely on it to respond to alerts, query systems, and check the state of things after an action. We needed security controls and operational fixes, and there are still constraints to solve, but based on our experience so far, we are glad we adopted it.

---

**Related posts**

- [Do Document Links Help AI Find What It Needs?](/en/posts/does-linking-knowledge-help-ai/) — an experiment on whether links help AI navigate the team knowledge base the agent relies on
- [Three Questions on the Way to AIOps](https://blog.afinit.com/aiops-agent-architecture) — the design principles behind this agent (AFINIT team blog, Korean)
