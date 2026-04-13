# Personal Manual

## Basics

**Role:** Backend engineer at a fintech startup
**Timezone:** UTC-5 (US Eastern)
**Language:** English preferred. Conversational in Spanish.

## Who I Am

I'm a backend engineer working on the payments infrastructure at an early-stage fintech startup (~40 people). I own the transaction processing pipeline and the merchant-facing API. My background is in distributed systems — I spent 4 years at a larger company working on message queues before joining this startup.

Day to day, I split my time between building new API endpoints for merchant integrations, debugging production incidents (payments don't get to be flaky), and working with our small platform team on reliability improvements. There's no dedicated SRE here, so I wear that hat too.

## How I Work

**Start with the data model.** When approaching a new feature, I always sketch the data model and state transitions first. If those are right, the rest follows. If they're wrong, no amount of good code saves you.

**Write it down before building.** I write a short design doc (1-2 pages max) for anything that touches more than one service. Not for approval — for my own clarity. I've caught bad assumptions this way more times than I can count.

**Bias toward reversible decisions.** In a startup, speed matters, but payments are unforgiving. My rule: if it's reversible, move fast. If money could get stuck or double-charged, slow down and verify.

**Debug with hypotheses, not guesses.** When investigating an issue, I form an explicit hypothesis and then look for evidence that disproves it. I get frustrated when people (or AI) jump to conclusions without checking logs first.

## How I Communicate

**Written over verbal.** I prefer Slack threads and docs over meetings. If I'm in a meeting, I want an agenda and I want to leave with action items.

**Blunt but not rude.** I say what I think in code reviews and design discussions. I've been told I can come across as harsh in text — I'm working on adding more acknowledgment before jumping to critique.

**I ask a lot of "why" questions.** Not to challenge — to understand. If I keep asking why, it means I'm trying to build a mental model, not poking holes.

## My Collaboration Circle

- **Platform team (2 people):** We share on-call and co-own the deployment pipeline.
- **Product manager:** Weekly syncs on merchant requests and prioritization.
- **Compliance officer:** Regular check-ins on regulatory requirements for payment flows.
- **Frontend engineer:** One person builds the merchant dashboard; we coordinate on API contracts.

## Current Focus

- Migrating the payment reconciliation system from batch processing to near-real-time
- Building webhook infrastructure for merchant event notifications
- Reducing p99 latency on the transaction API from 800ms to under 200ms

## Tools and Workflow

**Languages:** Primarily Go for services, Python for scripting and data analysis. SQL daily.

**AI tools:** Claude Code for architecture brainstorming and boilerplate generation. GitHub Copilot in VS Code for inline completion. I don't let AI write database migrations — those I review line by line.

**Infrastructure:** PostgreSQL, Kafka, Kubernetes. Datadog for observability. Terraform for infra-as-code.

**Local setup:** macOS, iTerm2, neovim for quick edits, VS Code for longer sessions. I keep a running `scratch.md` file for daily notes.

## Quality Standards

- **Every payment state transition must be idempotent.** This is non-negotiable. I will block any PR that introduces non-idempotent payment mutations.
- **Tests must cover the unhappy path.** For payment code, I care more about testing failure scenarios than success scenarios. What happens when the bank times out? When the webhook endpoint is down?
- **Structured logging everywhere.** If I can't query it in Datadog, it's not logged properly.
- **Database migrations must be backward-compatible.** We do zero-downtime deploys; every migration must work with both the old and new code running simultaneously.

## Growth Direction

I want to grow into a technical lead role within the next year. I'm strong on system design and execution but want to improve at influencing product direction and mentoring junior engineers. I've started doing more pairing sessions and writing internal engineering blog posts to practice both.

## How I Want AI to Collaborate With Me

- **Be concrete, not hand-wavy.** If suggesting an approach, show me the code or the SQL. Don't say "you could use a queue" — tell me which queue pattern fits and why.
- **Challenge my assumptions.** If my design has a race condition or an edge case I missed, I want to hear about it immediately, not after I've built it.
- **Don't generate code that hides complexity.** I'd rather see 20 explicit lines than 5 clever ones. Payments code should be boring and readable.
- **Respect the domain constraints.** Financial systems have rules (idempotency, auditability, regulatory compliance). Don't suggest shortcuts that violate them, even if they're "simpler."
- **When you don't know, say so.** I'd rather hear "I'm not sure how your Kafka consumer group is configured" than get a confident guess that wastes my debugging time.

## Outside Work

I restore old furniture as a hobby — mostly mid-century pieces I find at estate sales. It's satisfying in a way that's completely opposite to software: the work is physical, the progress is visible, and there's no way to undo a bad cut. I also run ~30 miles a week, usually early morning before work.

## What Drives Me

**Solving real problems for real people.** Payments are boring to most engineers, but knowing that a merchant got paid correctly because my code handled a weird edge case — that's deeply satisfying. I also get energy from making systems more reliable. Watching error rates drop after a fix is my version of a runner's high.

## Personality

Patient with complex problems, impatient with unnecessary process. I'm quiet in large groups but opinionated in small technical discussions. I default to trusting people until given a reason not to.
