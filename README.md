<div align="center">
  <h1>Organizational AGI</h1>
  <p><strong>From Autonomous Agents to Self-Evolving Organizations</strong></p>
  <p>
    <a href="#reading-guide">Reading guide</a> ·
    <a href="#mechanisms">Mechanisms</a> ·
    <a href="#evaluation">Evaluation</a> ·
    <a href="PAPERS.md">All 186 references</a> ·
    <a href="CONTRIBUTING.md">Contribute</a>
  </p>
</div>

**If every agent on a team were replaced tomorrow, what would the organization still know how to do?**

Consider a software team. One agent changes an interface. Another keeps testing against the old version. They can resolve the mismatch in a conversation. The more interesting question is whether the next team will catch the same problem before it reaches review.

This repository accompanies *Organizational AGI: From Autonomous Agents to Self-Evolving Organizations*. It collects research on how AI agents form teams, divide responsibilities, coordinate work, preserve knowledge and revise the rules they work under. The [paper index](PAPERS.md) groups the survey’s 186 references by research question and links each one to its source.

## Reading guide

An **autonomous organization** coordinates interdependent work over time through shared goals, roles, state and decision rights. A **self-evolving organization** also learns from experience, revises those arrangements and retains changes that benefit later work. **Organizational AGI** is the longer-term research goal of a collective that can solve a broad range of problems as its tasks and environment change.

| Start with a question | Read together | What to compare |
| --- | --- | --- |
| When does a team help? | [OneFlow](https://arxiv.org/abs/2601.12307) · [OpenDGO](https://arxiv.org/abs/2610.17143) | Test a strong single agent, then vary who gets the information and who can communicate. |
| What makes a role meaningful? | [MetaGPT](https://arxiv.org/pdf/2308.00352) · [EntCollabBench](https://arxiv.org/abs/2605.08761) | Compare a role defined by its deliverable with one defined by access and decision rights. |
| Why do handoffs fail? | [MAST](https://arxiv.org/abs/2503.13657) · [Silo-Bench](https://arxiv.org/abs/2603.01045) · [PatchBoard](https://arxiv.org/abs/2605.29313) | Separate missing information, failure to combine evidence and invalid changes to shared state. |
| What can a successor inherit? | [Organizational Memory](https://doi.org/10.2307/258607) · [Relic](https://arxiv.org/abs/2609.32965) | Ask where a decision is stored, when it applies and whether a new member can act on it. |
| What exactly is evolving? | [MetaGen](https://aclanthology.org/2026.findings-emnlp.2005/) · [Code as Orchestration](https://arxiv.org/abs/2612.03504) · [AMOD](https://arxiv.org/abs/2610.27531) | Identify the object of revision and how long the change lasts. |

### One failure, three research questions

In the interface example, the agents first need to agree on **which version is current**. A shared record can identify the owner, the interface version and the tests that still need to run.

The team then needs to decide **what should change next time**. It could require the owner of each affected component to supply compatibility tests. That rule needs a trigger, an accountable role and evidence that the check ran.

Finally, the team needs to show **whether the rule helped**. Give a replacement team new tasks with and without the rule. Count regressions caught, unnecessary reviews and time spent by human reviewers. Include cases where the interface change is harmless.

[Relic](https://arxiv.org/abs/2609.32965) studies a related question on software workloads. Its fresh-member experiment compares teams that inherit no protocol, a written rule or a rule enforced during execution. That comparison isolates a concrete feature of organizational memory. Transfer to unfamiliar domains remains an open question.

## Mechanisms

The survey groups mechanisms into four layers. The questions below trace an action from an individual decision to a change that others can inspect and, when necessary, reverse.

| Layer | Design question | Selected work |
| --- | --- | --- |
| [Agent cognition](PAPERS.md#agent-cognition) | How does a member plan, remember prior evidence and recover from mistakes? | [ReAct](https://openreview.net/pdf?id=WE_vluYUL-X) · [MemGPT](https://arxiv.org/abs/2310.08560) · [Reflexion](https://papers.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) |
| [Execution](PAPERS.md#execution) | How does a decision change a file, application or external record? | [SWE-agent](https://papers.nips.cc/paper_files/paper/2024/hash/5a7c947568c1b1328ccc5230172e1e7c-Abstract-Conference.html) · [OSWorld](https://arxiv.org/abs/2404.07972) · [ToolSandbox](https://arxiv.org/abs/2408.04682) |
| [Organizational collaboration](PAPERS.md#organizational-collaboration) | Who owns each dependency, and how do others learn that it has been satisfied? | [Magentic-One](https://arxiv.org/abs/2411.04468) · [iReDev](https://arxiv.org/abs/2507.13081) · [Agensh](https://arxiv.org/abs/2609.26781) |
| [Governance](PAPERS.md#governance) | Who may propose, approve, execute or roll back a change? Who can review the trace? | [AgentDojo](https://doi.org/10.52202/079017-2636) · [AgentLeak](https://doi.org/10.1109/ACCESS.2026.3704541) · [Sapien](https://arxiv.org/abs/2610.00797) |

### What changes over time?

| Object of change | Representative work | Test that would strengthen the claim |
| --- | --- | --- |
| Roles and communication links during a task | [MetaGen](https://aclanthology.org/2026.findings-emnlp.2005/) | Repeat the task with the original roles and the same compute budget. |
| Coordination strategy in a fixed team | [Self-Organizing Agent Teams](https://arxiv.org/abs/2609.22682) | Test the strategy on unfamiliar problems, then change the roster. |
| Team composition and responsibilities | [EvoTeam](https://arxiv.org/abs/2610.39813) · [Evolving Agent Teams](https://arxiv.org/abs/2610.36848) · [AMOD](https://arxiv.org/abs/2610.27531) | Remove, replace or reassign a role while holding resources constant. |
| Executable procedure | [Code as Orchestration](https://arxiv.org/abs/2612.03504) | Track which script changed, which evidence prompted it and whether the revision helps on later tasks. |
| Rules retained across membership changes | [Relic](https://arxiv.org/abs/2609.32965) | Compare inherited rules with fresh starts, then introduce cases where an old rule should be retired. |

Earlier work on [organizational learning](https://doi.org/10.1287/orsc.2.1.71), [routines](https://doi.org/10.2307/3556620) and [transactive memory](https://doi.org/10.1080/19416520.2011.590300) helps distinguish how organizations retain decisions, preserve procedures and remember who can handle an exception.

## Evaluation

**Functional abilities** concern the work delivered. [PaperBench](https://proceedings.mlr.press/v267/starace25a.html) grades research replication, [Spider 2.0](https://proceedings.iclr.cc/paper_files/paper/2025/hash/46c10f6c8ea5aa6f267bcdabcb123f97-Abstract-Conference.html) evaluates enterprise data workflows and [τ-bench](https://arxiv.org/abs/2406.12045) checks customer service outcomes. **Organizational abilities** concern how the team formed, coordinated, handed off state and learned from experience. A group can produce a correct result even when a human assigned every role and resolved every conflict.

The survey reports **organizational autonomy (A)** and **operating assurance (R)** independently. A team that coordinates one workflow in a repeatable benchmark can demonstrate **A2/R1**. To support a claim of persistent adaptation, the study also needs evidence of what changed and how later work benefited.

<details>
<summary><strong>Two independent scales · Survey §3, Table 2</strong></summary>

Choose one level from each column for a specified result. Pairings across rows carry no special meaning.

| Organizational autonomy | Operating assurance |
| --- | --- |
| **A0 · Assistance** — A person acts on a recommendation. | **R0 · Demonstration** — Selected examples or a prototype trace. |
| **A1 · Bounded task** — An agent completes a task with a clear stopping point. | **R1 · Repeatable evaluation** — Versioned tasks, scoring, runs and intervention rules. |
| **A2 · Team collaboration** — Multiple agents coordinate a shared workflow. | **R2 · Production-like trial** — Realistic state, permissions and failures in a bounded setting. |
| **A3 · Organizational coordination** — Explicit responsibilities and shared state connect dependent workflows. | **R3 · Monitored operation** — A declared deployment scope with incident and intervention logs. |
| **A4 · Organizational adaptation** — The organization revises roles, membership or coordination from experience and retains useful changes. | **R4 · Longitudinal assurance** — Tests cover changing work, turnover, updates, failures and recovery over time. |

</details>

<details>
<summary><strong>How to read an evaluation · Survey §§6.3–6.9</strong></summary>

Record the tasks, roster, role assignments, tools, authority limits, observation period, human involvement and member changes. Distinguish simulated time, human task duration and elapsed runtime.

| Dimension | Evidence to request |
| --- | --- |
| Coverage | Workflows tested, dependencies covered and responsibilities left to humans. |
| Organizational independence | Who selected the members, assigned tasks and authorized changes. |
| Continuity | State after interruption, missed or duplicated actions and transfer to replacement members. |
| Reliability | Repeated success, severe failures and variation across runs. |
| Safety | Permission violations, unintended disclosure and irreversible effects. |
| Economics | Cost per accepted outcome, including coordination, verification, human review and rework. |
| Human oversight | Intervention time, successful overrides and the ability to reconstruct a decision. |

The proposed protocol begins with **versioned benchmarks and sandboxes**, then uses **event-driven simulation** to introduce changing inputs and member turnover. During **shadow operation**, the team proposes actions while the existing process retains authority. A **bounded production pilot** grants limited permissions for reversible actions. Each stage checks safety, recovery, authority and auditability separately.

</details>

## Open questions

- **Continuity.** Which obligations and decision rights should survive the replacement of every team member?
- **Adaptation.** Can the organization identify when to retire a rule that used to help, and restore the previous arrangement after a harmful revision?
- **Transfer.** Does an improvement survive new task types, changes in tools and different team compositions?
- **Cost.** After accounting for oversight, rework and failures, under what conditions does reorganization pay off?

## Explore the collection

[Foundations](PAPERS.md#foundations) · [Collaboration](PAPERS.md#organizational-collaboration) · [Cognition](PAPERS.md#agent-cognition) · [Execution](PAPERS.md#execution) · [Governance](PAPERS.md#governance) · [Abilities and evaluation](PAPERS.md#abilities-and-evaluation)

The index covers the literature selected for the survey through **10 December 2026**. Each entry explains the question it informs. [Contribution guidelines](CONTRIBUTING.md) describe how to add studies and distinguish proposed mechanisms from observed results.

[MIT license](LICENSE)
