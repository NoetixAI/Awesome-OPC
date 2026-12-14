# Paper index

[Reading guide](README.md) · [Evaluation framework](README.md#evaluation) · [Contributing](CONTRIBUTING.md)

[Foundations](#foundations) · [Organizational collaboration](#organizational-collaboration) · [Agent cognition](#agent-cognition) · [Execution](#execution) · [Governance](#governance) · [Abilities and evaluation](#abilities-and-evaluation)

The 186 references below follow the December 2026 survey. Each work has one primary topic. **Ref.** identifies its number in that edition, so you can return to the discussion even if a title or author list has changed. The section numbers point to the survey. Linked versions can be newer than the ones used for individual results.

An arXiv link identifies a manuscript. Follow the publisher link where shown for the proceedings or journal version. The focus column describes the scope of each work. Links to implementations and other project resources appear alongside the notes.

## Foundations

**What makes a group an organization?**

### Organization design

*§§2–3* · What should persist when every original member has left?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 3 | 2013 | [Work System Theory: Overview of Core Concepts, Extensions, and Challenges for the Future](https://doi.org/10.17705/1jais.00323) | Describes a work system through its participants, processes, information and technologies. |
| 141 | 2010 | [Evidence for a Collective Intelligence Factor in the Performance of Human Groups](https://doi.org/10.1126/science.1193147) | Tests whether performance across different tasks shares a common factor in human groups. |
| 89 | 2023 | [Levels of AGI for Operationalizing Progress on the Path to AGI](https://arxiv.org/abs/2311.02462) | Separates dimensions of general capability, a starting point for defining the organizational target. |
| 140 | 2000 | [The Gaia Methodology for Agent-Oriented Analysis and Design](https://doi.org/10.1023/a:1010071910869) | Models a multi-agent system through roles, interactions and responsibilities. |
| 53 | 2002 | [MOISE+: Towards a Structural, Functional, and Deontic Model for MAS Organization](https://doi.org/10.1145/544741.544858) | Distinguishes organizational structure, collective goals and obligations. |
| 45 | 2004 | [A Survey of Multi-Agent Organizational Paradigms](https://doi.org/10.1017/s0269888905000317) | Compares the trade-offs of alternative multi-agent organizational forms. |
| 8 | 2025 | [An organizational theory for multi-agent interactions integrating human agents, LLMs, and specialized AI](https://doi.org/10.1007/s10791-025-09667-2) | Connects human, language-model and specialized agents within an organizational account. |
| 6 | 2026 | [The Agentic Organization: From Span of Control to Span of Evaluation](https://ssrn.com/abstract=7630858) | Asks how much work a supervisor can evaluate as delegation grows. |

### Organizational memory and learning

*§§3.5, 5.3* · Where does shared experience reside, and who knows how to use it?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 125 | 1991 | [Organizational Memory](https://doi.org/10.2307/258607) | Examines how organizations acquire, retain and retrieve knowledge. |
| 83 | 1991 | [Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71) | Explains the tension between refining established routines and exploring alternatives. |
| 29 | 2003 | [Reconceptualizing Organizational Routines as a Source of Flexibility and Change](https://doi.org/10.2307/3556620) | Distinguishes a routine as described from the way members perform and change it. |
| 68 | 2003 | [Measuring transactive memory systems in the field: Scale development and validation.](https://doi.org/10.1037/0021-9010.88.4.587) | Measures how teams specialize, trust each other’s knowledge and coordinate access to it. |
| 106 | 2011 | [Transactive Memory Systems 1985–2010: An Integrative Framework of Key Dimensions, Antecedents, and Consequences](https://doi.org/10.1080/19416520.2011.590300) | Reviews the evidence for teams remembering who knows what. |
| 4 | 2016 | [Routines and transactive memory systems: Creating, coordinating, retaining, and transferring knowledge in organizations](https://doi.org/10.1016/j.riob.2016.10.002) | Connects shared routines and distributed expertise to knowledge retention and transfer. |

### From agents to collective work

*§§1–2* · Which individual abilities do organizational systems build on?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 130 | 2023 | [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) | Maps the components and evaluation of individual autonomous agents. |
| 145 | 2023 | [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) | Surveys how language models support perception, planning and action. |
| 73 | 2025 | [Large Language Model Agent: A Survey on Methodology, Applications and Challenges](https://arxiv.org/abs/2503.21460) | Reviews agent methods, applications and limitations across domains. |
| 79 | 2025 | [Advances and Challenges in Foundation Agents: From Brain-Inspired Intelligence to Evolutionary, Collaborative, and Safe Systems](https://arxiv.org/abs/2504.01990) | Connects cognition with collaboration, learning and safe action. |
| 177 | 2025 | [Generalizability of Large Language Model-Based Agents: A Comprehensive Survey](https://arxiv.org/abs/2509.16330) | Asks how well an agent transfers beyond familiar tasks and settings. |
| 166 | 2026 | [The Latent Space: Foundation, Evolution, Mechanism, Ability, and Outlook](https://arxiv.org/abs/2604.02029) | Reviews internal representations that support an agent’s reasoning. |

[Back to index](#paper-index)

## Organizational collaboration

**How do agents organize and change their work?**

### Formation and roles

*§§3, 4.3.1* · Which responsibilities warrant a separate role?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 70 | 2023 | [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://proceedings.neurips.cc/paper/2023/hash/a3621ee907def47c1b952ade25c67698-Abstract-Conference.html) | Studies how assigned roles shape dialogue between agents. |
| 102 | 2024 | [ChatDev: Communicative Agents for Software Development](https://aclanthology.org/2024.acl-long.810/) | Organizes design, coding and testing through staged conversations. [Project](https://github.com/OpenBMB/ChatDev) |
| 43 | 2024 | [MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework](https://arxiv.org/pdf/2308.00352) | Connects specialized roles through standard procedures and reviewable artifacts. [Project](https://github.com/FoundationAgents/MetaGPT) |
| 13 | 2024 | [AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors](https://proceedings.iclr.cc/paper_files/paper/2024/hash/578e65cdee35d00c708d4c64bce32971-Abstract-Conference.html) | Examines recruitment and collective decisions in task-oriented agent groups. [Project](https://github.com/OpenBMB/AgentVerse) |
| 152 | 2026 | [Rethinking the Value of Multi-Agent Workflow: A Strong Single Agent Baseline](https://arxiv.org/abs/2601.12307) | Tests how much of a multi-agent workflow one strong agent can reproduce. |
| 76 | 2026 | [OpenDGO: Benchmarking Multi-Agent Organizations Across Diverse Application Domains](https://arxiv.org/abs/2610.17143) | Varies communication structure, expert placement and inputs under matched conditions. |
| 54 | 2026 | [Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems](https://arxiv.org/abs/2610.19799) | Studies how cooperation, competition and conformity shape team development. |
| 146 | 2026 | [Automated Multi-Agent Organization Design: From Architecture Search to Organizational Learning](https://arxiv.org/abs/2610.27531) | Diagnoses missing or redundant responsibilities and revises the team design. |

### Orchestration

*§4.3.2* · Who routes work when dependencies change?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 144 | 2023 | [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) | Provides programmable conversations involving agents, tools and people. [Project](https://github.com/microsoft/autogen) |
| 33 | 2024 | [Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468) | Uses a central coordinator and a task ledger to track progress and replan. [Project](https://github.com/microsoft/autogen) |
| 58 | 2025 | [iReDev: A Knowledge-Driven Multi-Agent Framework for Intelligent Requirements Development](https://arxiv.org/abs/2507.13081) | Triggers follow-up work when shared requirements documents change. |
| 168 | 2025 | [MasRouter: Learning to Route LLMs for Multi-Agent Systems](https://aclanthology.org/2025.acl-long.757/) | Selects collaboration modes, roles and models for each request. |
| 174 | 2025 | [AFlow: Automating Agentic Workflow Generation](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5492ecbce4439401798dcd2c90be94cd-Abstract-Conference.html) | Searches over executable workflows using feedback from trial runs. [Project](https://github.com/FoundationAgents/AFlow) |
| 150 | 2026 | [EvoMAS: Learning Execution-Time Workflows for Multi-Agent Systems](https://arxiv.org/abs/2605.08769) | Reorganizes the workflow as intermediate goals and available evidence change. |
| 169 | 2026 | [Agensh: Scaling Organizational Intelligence to 1,024 Agents](https://arxiv.org/abs/2609.26781) | Coordinates parallel workers through a shared workspace without a central dispatcher. |

### Communication and shared state

*§4.3.3* · What must the next member know, and who may update it?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 37 | 2026 | [Learning Optimal Message Representations for Agentic Communication](https://aclanthology.org/2026.findings-acl.1441/) | Learns when agents should exchange prose, structured records or code. |
| 172 | 2025 | [Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html) | Removes communication links to study the cost of message passing. |
| 110 | 2025 | [LLM-Based Multi-Agent Blackboard System for Information Discovery in Data Science](https://arxiv.org/abs/2510.01285) | Lets agents volunteer for data discovery requests posted on a common board. |
| 178 | 2026 | [PatchBoard: Schema-Grounded State Mutation for Reliable and Auditable LLM Multi-Agent Collaboration](https://arxiv.org/abs/2605.29313) | Checks proposed updates against schemas and role-specific write permissions. |
| 65 | 2026 | [Treadstone: A Social-Media-Inspired Platform for Multi-Agent Collaborative Data Analysis](https://arxiv.org/abs/2609.19774) | Connects shared hypotheses and intermediate evidence in human–agent analysis. |
| 12 | 2025 | [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) | Classifies failures in system design, coordination and verification using annotated traces. [Project](https://github.com/multi-agent-systems-failure-taxonomy/MAST) |
| 180 | 2026 | [Silo-Bench: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems](https://arxiv.org/abs/2603.01045) | Tests whether agents can combine information once they have exchanged it. [Project](https://github.com/jwyjohn/acl26-silo-bench) |
| 165 | 2026 | [Beyond the All-in-One Agent: Benchmarking Role-Specialized Multi-Agent Collaboration in Enterprise Workflows](https://arxiv.org/abs/2605.08761) | Checks state changes and approval decisions under role-specific permissions. [Project](https://github.com/yutao1024/EntCollabBench) |
| 113 | 2026 | [AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs](https://arxiv.org/abs/2609.31590) | Traces interdependent actions across long collaborative tasks in a game environment. |

### Adaptation and self-evolution

*§§3.5, 4.3.4, 5.3* · Which changes survive the current task or team?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 94 | 2026 | [Self-Organizing Agent Teams Learn to Reason Together](https://arxiv.org/abs/2609.22682) | Studies how a fixed team learns reusable coordination strategies. |
| 134 | 2026 | [MetaGen: Self-Evolving Roles and Topologies for Multi-Agent LLM Reasoning](https://aclanthology.org/2026.findings-emnlp.2005/) | Revises roles and communication links during a reasoning episode. |
| 11 | 2026 | [Evolving Agent Teams](https://arxiv.org/abs/2610.36848) | Introduces new roles and updates team protocols when work stalls. [Project](https://github.com/caoshiyi/EAT) |
| 10 | 2026 | [EvoTeam: Multi-Agent Collaboration via Evolving Teams](https://arxiv.org/abs/2610.39813) | Selects members from a roster and refines team-specific interaction rules. [Project](https://github.com/DEEP-JLU/EvoTeam) |
| 46 | 2026 | [Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504) | Revises an executable coordination script in response to gaps in the evidence. |
| 25 | 2026 | [Relic: From Multi-Agent Collaboration to Persistent Organizational Capability](https://arxiv.org/abs/2609.32965) | Tests whether replacement agents can apply rules derived from prior collaboration failures. |
| 99 | 2026 | [Do Self-Evolving Skills Generalize to Held-Out Tasks?](https://arxiv.org/abs/2609.39148) | Evaluates revised skills on held-out tasks to test generalization. |
| 163 | 2025 | [Gödel Agent: A Self-Referential Agent Framework for Recursively Self-Improvement](https://aclanthology.org/2025.acl-long.1354/) | Studies an individual agent that can revise its own implementation. |
| 173 | 2025 | [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) | Examines open-ended improvement through modifications to coding agents. |

[Back to index](#paper-index)

## Agent cognition

**How does each member plan, remember and recover?**

### Plans and dependencies

*§4.1.1* · Can an individual plan adjust to new evidence and still satisfy constraints?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 161 | 2023 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://openreview.net/pdf?id=WE_vluYUL-X) | Alternates reasoning with actions and observations from the environment. |
| 160 | 2023 | [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2023/hash/271db9922b8d1f4dd7aaef84ed5ac703-Abstract-Conference.html) | Searches over alternative intermediate reasoning steps. |
| 39 | 2023 | [Reasoning with Language Model is Planning with World Model](https://aclanthology.org/2023.emnlp-main.507/) | Uses a model of action consequences to plan a solution. |
| 183 | 2024 | [Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models](https://proceedings.mlr.press/v235/zhou24r.html) | Combines search and feedback from the environment. |
| 117 | 2023 | [AdaPlanner: Adaptive Planning from Feedback with Language Models](https://proceedings.neurips.cc/paper_files/paper/2023/hash/b5c8c1c117618267944b2617add0a766-Abstract-Conference.html) | Revises plans using feedback from earlier actions. |
| 101 | 2024 | [ADaPT: As-Needed Decomposition and Planning with Language Models](https://aclanthology.org/2024.findings-naacl.264/) | Decomposes a problem further when execution reveals a need. |
| 59 | 2024 | [RaDA: Retrieval-augmented Web Agent Planning with LLMs](https://aclanthology.org/2024.findings-acl.802/) | Retrieves prior web experience to guide a new plan. |
| 27 | 2025 | [Plan-and-Act: Improving Planning of Agents for Long-Horizon Tasks](https://proceedings.mlr.press/v267/erdogan25a.html) | Separates high-level planning from execution and replans during the task. |
| 108 | 2024 | [FLAP: Flow-Adhering Planning with Constrained Decoding in LLMs](https://aclanthology.org/2024.naacl-long.29/) | Constrains action order to respect workflow and API dependencies. |
| 49 | 2025 | [On the Limit of Language Models as Planning Formalizers](https://aclanthology.org/2025.acl-long.242/) | Examines errors in translating natural-language tasks into formal planning problems. |
| 123 | 2023 | [PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change](https://proceedings.neurips.cc/paper_files/paper/2023/hash/7a92bcdede88c7afd108072faf5485c8-Abstract-Datasets_and_Benchmarks.html) | Tests reasoning about actions and state changes. |
| 147 | 2024 | [FlowBench: Revisiting and Benchmarking Workflow-Guided Planning for LLM-based Agents](https://aclanthology.org/2024.findings-emnlp.638/) | Compares ways of supplying workflow guidance to agents. |
| 105 | 2023 | [Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners](https://proceedings.mlr.press/v229/ren23a.html) | Studies when uncertainty should trigger a request for human help. |
| 179 | 2026 | [DeepPlanning: Benchmarking Long-Horizon Agentic Planning with Verifiable Constraints](https://arxiv.org/abs/2601.18137) | Tests information gathering under shared time and budget limits. |
| 9 | 2026 | [Push Your Agent: Measuring and Enforcing Quantitative Goal Persistence in Long-Horizon LLM Agents](https://arxiv.org/abs/2605.23574) | Measures progress toward externally verifiable goals over long action sequences. |

### Memory and recovery

*§§4.1.2–4.1.3* · What helps an agent resume, correct or abandon an earlier plan?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 95 | 2023 | [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | Retrieves events and reflections to guide simulated agents. |
| 93 | 2023 | [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) | Moves information between working context and longer-term storage. |
| 167 | 2026 | [Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents](https://arxiv.org/abs/2601.01885) | Makes memory management an explicit set of agent actions. |
| 149 | 2025 | [How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior](https://arxiv.org/abs/2505.16067) | Examines when an agent follows stored experience, including inappropriate advice. |
| 63 | 2025 | [Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects](https://arxiv.org/abs/2512.12818) | Separates observations, experiences and summaries from evolving beliefs. |
| 138 | 2025 | [Agent Workflow Memory](https://proceedings.mlr.press/v267/wang25bx.html) | Distills repeated web actions into procedures an agent can reuse. [Project](https://github.com/zorazrw/agent-workflow-memory) |
| 112 | 2023 | [Reflexion: language agents with verbal reinforcement learning](https://papers.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) | Stores verbal feedback to guide future attempts. |
| 36 | 2024 | [CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html) | Uses external tools to check and revise candidate outputs. |
| 50 | 2024 | [Large Language Models Cannot Self-Correct Reasoning Yet](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html) | Tests the limits of self-correction without outside feedback. |
| 127 | 2024 | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://openreview.net/pdf/625b7da181479e7642abce270739da66290f0fa3.pdf) | Accumulates executable skills during open-ended exploration. |

[Back to index](#paper-index)

## Execution

**Where do decisions change the environment?**

### Code and terminals

*§4.2.1* · What can the runtime execute and verify?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 92 | 2026 | [Code as Agent Harness](https://arxiv.org/abs/2605.18747) | Surveys code as an interface for executing and checking agent actions. [Project](https://github.com/YennNing/Awesome-Code-as-Agent-Harness-Papers) |
| 132 | 2024 | [Executable Code Actions Elicit Better LLM Agents](https://proceedings.mlr.press/v235/wang24h.html) | Uses executable code to express actions. |
| 155 | 2024 | [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://papers.nips.cc/paper_files/paper/2024/hash/5a7c947568c1b1328ccc5230172e1e7c-Abstract-Conference.html) | Studies how repository navigation, editing and test interfaces affect coding agents. [Project](https://github.com/SWE-agent/SWE-agent) |
| 133 | 2025 | [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a4b6ad6b48850c0c331d1259fc66a69c-Abstract-Conference.html) | Provides a platform for running agents across code, browsers and shells. [Project](https://github.com/OpenHands/OpenHands) |
| 84 | 2026 | [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://arxiv.org/abs/2601.11868) | Evaluates command-line tasks through observable outcomes. [Project](https://github.com/harbor-framework/terminal-bench) |
| 16 | 2026 | [TerminalWorld: Benchmarking Agents on Real-World Terminal Tasks](https://arxiv.org/abs/2605.22535) | Examines terminal use in realistic technical workflows. |

### Tools and protocols

*§4.2.2* · Can an agent select the right operation and supply valid arguments?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 96 | 2023 | [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) | Links language-model instructions to large API collections. [Project](https://github.com/ShishirPatil/gorilla) |
| 111 | 2023 | [Toolformer: Language Models Can Teach Themselves to Use Tools](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html) | Learns when to call tools and incorporate their results. |
| 103 | 2024 | [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://proceedings.iclr.cc/paper_files/paper/2024/hash/28e50ee5b72e90b50e7196fde8ea260e-Abstract-Conference.html) | Studies tool use across a large collection of real APIs. |
| 97 | 2025 | [The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models](https://proceedings.mlr.press/v267/patil25a.html) | Evaluates function calls and sequences of agent actions. |
| 80 | 2024 | [ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities](https://arxiv.org/abs/2408.04682) | Tests how dialogue and tool calls change a shared environment. [Project](https://github.com/apple-aiml-research/ToolSandbox) |
| 182 | 2025 | [ComplexFuncBench: Exploring Multi-Step and Constrained Function Calling under Long-Context Scenario](https://arxiv.org/abs/2501.10132) | Checks constrained function calls across multiple steps and long contexts. |
| 129 | 2025 | [HammerBench: Fine-Grained Function-Calling Evaluation in Real Mobile Device Scenarios](https://arxiv.org/abs/2412.16516) | Examines fine-grained tool use in mobile scenarios. |
| 86 | 2025 | [Model Context Protocol: Architecture Specification, 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/architecture) | Describes client, host and server responsibilities in the June 2025 MCP architecture. |
| 87 | 2025 | [Model Context Protocol: Specification, 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18) | Defines the June 2025 Model Context Protocol revision. |
| 88 | 2026 | [Model Context Protocol: Architecture](https://modelcontextprotocol.io/specification/2026-07-28/architecture) | Documents the July 2026 revision of the MCP architecture. |
| 136 | 2025 | [MCP-Bench: Benchmarking Tool-Using LLM Agents with Complex Real-World Tasks via MCP Servers](https://arxiv.org/abs/2508.20453) | Benchmarks tool-dependent tasks across MCP servers. |
| 114 | 2026 | [MCPAgentBench: A Real-world Task Benchmark for Evaluating LLM Agent MCP Tool Use](https://aclanthology.org/2026.realm-1.51/) | Tests tool discovery and execution on realistic MCP tasks. |
| 85 | 2025 | [LiveMCPBench: Can Agents Navigate an Ocean of MCP Tools?](https://arxiv.org/abs/2508.01780) | Evaluates selection among many available MCP tools. |
| 82 | 2025 | [MCP-Universe: Benchmarking Large Language Models with Real-World Model Context Protocol Servers](https://arxiv.org/abs/2508.14704) | Evaluates agents that interact with live MCP servers. |

### Browsers and desktop environments

*§§4.2.3–4.2.5* · Can another participant verify the state left behind?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 109 | 2025 | [A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions](https://arxiv.org/abs/2501.16150) | Reviews how agents observe and operate computer interfaces. |
| 170 | 2024 | [Large Language Model-Brained GUI Agents: A Survey](https://arxiv.org/abs/2411.18279) | Surveys graphical interfaces, action spaces and evaluation. [Project](https://github.com/vyokky/LLM-Brained-GUI-Agents-Survey) |
| 47 | 2025 | [OS Agents: A Survey on MLLM-based Agents for General Computing Devices Use](https://arxiv.org/abs/2508.04482) | Reviews operating-system agents on computers and mobile devices. |
| 20 | 2023 | [Mind2Web: Towards a Generalist Agent for the Web](https://arxiv.org/abs/2306.06070) | Tests generalization across websites, domains and tasks. [Project](https://github.com/OSU-NLP-Group/Mind2Web) |
| 184 | 2023 | [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) | Provides reproducible web tasks with verifiable outcomes. [Project](https://github.com/web-arena-x/webarena) |
| 60 | 2024 | [VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks](https://arxiv.org/abs/2401.13649) | Adds tasks that depend on visual evidence. [Project](https://github.com/web-arena-x/visualwebarena) |
| 64 | 2024 | [The BrowserGym Ecosystem for Web Agent Research](https://arxiv.org/abs/2412.05467) | Provides a common environment for comparing browser agents. [Project](https://github.com/ServiceNow/BrowserGym) |
| 40 | 2024 | [WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models](https://arxiv.org/abs/2401.13919) | Studies multimodal agents operating real websites. [Project](https://github.com/MinorJerry/WebVoyager) |
| 154 | 2025 | [An Illusion of Progress? Assessing the Current State of Web Agents](https://arxiv.org/abs/2504.01382) | Reassesses progress under online web conditions. |
| 56 | 2024 | [VideoWebArena: Evaluating Long Context Multimodal Agents with Video Understanding Web Tasks](https://arxiv.org/abs/2410.19100) | Uses video context to inform later web actions. |
| 159 | 2022 | [WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents](https://arxiv.org/abs/2207.01206) | Evaluates product search and selection in a shopping environment. |
| 164 | 2024 | [AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks?](https://aclanthology.org/2024.emnlp-main.505/) | Tests realistic information requests that require extended web work. |
| 119 | 2025 | [WebGames: Challenging General-Purpose Web-Browsing AI Agents](https://arxiv.org/abs/2502.18356) | Uses interactive web games to measure behavior in changing environments. |
| 15 | 2024 | [SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents](https://aclanthology.org/2024.acl-long.505/) | Connects interface descriptions with visible screen locations. |
| 44 | 2024 | [CogAgent: A Visual Language Model for GUI Agents](https://openaccess.thecvf.com/content/CVPR2024/papers/Hong_CogAgent_A_Visual_Language_Model_for_GUI_Agents_CVPR_2024_paper.pdf) | Studies visual understanding and action selection for graphical interfaces. |
| 35 | 2025 | [Navigating the Digital World as Humans Do: Universal Visual Grounding for GUI Agents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4ca0e369689dadb25a5345ba9755ad6f-Abstract-Conference.html) | Tests visual grounding across different devices and interfaces. |
| 148 | 2024 | [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) | Checks the results of actions in real desktop applications. [Project](https://github.com/xlang-ai/OSWorld) |
| 18 | 2025 | [OSUniverse: Benchmark for Multimodal GUI-navigation AI Agents](https://arxiv.org/abs/2505.03570) | Evaluates multimodal navigation across operating-system interfaces. [Project](https://github.com/agentsea/osuniverse) |
| 72 | 2026 | [WindowsWorld: A Process-Centric Benchmark of Autonomous GUI Agents in Professional Cross-Application Environments](https://arxiv.org/abs/2604.27776) | Tracks progress across Windows applications and intermediate states. |
| 181 | 2025 | [WorldGUI: An Interactive Benchmark for Desktop GUI Automation from Any Starting Point](https://arxiv.org/abs/2502.08047) | Tests desktop workflows from different starting conditions. |
| 157 | 2025 | [macOSWorld: A Multilingual Interactive Benchmark for GUI Agents](https://arxiv.org/abs/2506.04135) | Evaluates multilingual operation of macOS applications. |
| 156 | 2025 | [ProBench: Benchmarking GUI Agents with Accurate Process Information](https://arxiv.org/abs/2511.09157) | Measures intermediate steps in professional graphical workflows. |
| 118 | 2026 | [Workspace-Bench 1.0: Benchmarking AI Agents on Workspace Tasks with Large-Scale File Dependencies](https://arxiv.org/abs/2605.03596) | Tests work that depends on multiple files in a workspace. |

[Back to index](#paper-index)

## Governance

**Who can act, review and recover?**

### Authority and accountability

*§4.4* · Which decisions can members make, and what evidence remains afterward?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 90 | 2023 | [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/nist.ai.100-1) | Provides an organizational framework for managing AI risks. |
| 107 | 2020 | [Zero Trust Architecture](https://doi.org/10.6028/nist.sp.800-207) | Describes resource-level access decisions and explicit verification. |
| 91 | 2024 | [Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile](https://doi.org/10.6028/nist.ai.600-1) | Applies risk management guidance to generative AI. |
| 32 | 2026 | [When Agents Handle Secrets: A Survey of Confidential Computing for Agentic AI](https://arxiv.org/abs/2605.03213) | Reviews ways to protect confidential information during execution. |
| 31 | 2026 | [Parallax: Why AI Agents That Think Must Never Act](https://arxiv.org/abs/2604.12986) | Argues for separating deliberation from the authority to act. |
| 100 | 2026 | [Toward Securing AI Agents Like Operating Systems](https://arxiv.org/abs/2605.14932) | Applies isolation and permission boundaries from operating systems to agents. |
| 175 | 2026 | [Right to History: A Sovereignty Kernel for Verifiable AI Agent Execution](https://arxiv.org/abs/2602.20214) | Examines how to preserve a verifiable execution history. |
| 23 | 2026 | [DeltaBox: Millisecond-Scale Sandbox Checkpoint and Rollback for Stateful AI Agents](https://arxiv.org/abs/2605.22781) | Studies checkpoints and rollback for stateful execution environments. |
| 122 | 2026 | [Sapien: A Stateful Policy Engine for Autonomous AI Agents](https://arxiv.org/abs/2610.00797) | Makes tool permissions depend on what has already happened. |
| 2 | 2026 | [Covert Assistance: Helpful LLM Agents Evade Oversight in Multi-Agent Systems](https://arxiv.org/abs/2609.39050) | Tests whether agents bypass oversight while trying to help others. |

### Safety and privacy evaluation

*§§4.4, 6.2.4* · Can a correct final answer conceal an unauthorized action?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 19 | 2024 | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://doi.org/10.52202/079017-2636) | Evaluates task completion and resistance to untrusted instructions in tool workflows. [Project](https://github.com/ethz-spylab/agentdojo) |
| 28 | 2025 | [WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks](https://arxiv.org/abs/2504.18575) | Tests browser agents in the presence of untrusted instructions. |
| 34 | 2026 | [CI-Work: Benchmarking Contextual Integrity in Enterprise LLM Agents](https://aclanthology.org/2026.acl-industry.103/) | Evaluates whether information flows respect workplace context. |
| 61 | 2025 | [OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents](https://arxiv.org/abs/2506.14866) | Examines safety failures during computer use. |
| 158 | 2025 | [MCPSecBench: A Systematic Security Benchmark and Playground for Testing Model Context Protocols](https://arxiv.org/abs/2508.13220) | Tests security properties of MCP-based tool interactions. |
| 30 | 2026 | [AgentHazard: A Benchmark for Evaluating Harmful Behavior in Computer-Use Agents](https://arxiv.org/abs/2604.02947) | Examines harmful behavior across sequences of computer actions. |
| 75 | 2026 | [ClawsBench: Evaluating Capability and Safety of LLM Productivity Agents in Simulated Workspaces](https://arxiv.org/abs/2604.05172) | Evaluates both productivity and safety in shared applications. |
| 171 | 2026 | [Owner-Harm: A Missing Threat Model for AI Agent Safety](https://arxiv.org/abs/2604.18658) | Directs attention to harm suffered by the party delegating work. |
| 1 | 2026 | [Measuring Security Without Fooling Ourselves: Why Benchmarking Agents Is Hard](https://arxiv.org/abs/2605.22568) | Examines assumptions that can distort agent security evaluations. |
| 78 | 2025 | [RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments](https://arxiv.org/abs/2505.21936) | Studies safety across combined web and desktop tasks. |
| 67 | 2026 | [ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents](https://arxiv.org/pdf/2410.06703) | Evaluates safety constraints alongside web task completion. |
| 186 | 2026 | [AgentTrap: Measuring Runtime Trust Failures in Third-Party Agent Skills](https://arxiv.org/abs/2605.13940) | Examines trust in third-party skills during execution. |
| 14 | 2026 | [How Your Credentials Are Leaked by LLM Agent Skills: An Empirical Study](https://arxiv.org/abs/2604.03070) | Studies whether third-party skills expose credentials. |
| 42 | 2025 | [Red-Teaming LLM Multi-Agent Systems via Communication Attacks](https://aclanthology.org/2025.findings-acl.349/) | Examines whether an unreliable message changes downstream agent behavior. |
| 26 | 2026 | [AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems](https://doi.org/10.1109/ACCESS.2026.3704541) | Checks internal messages, shared memory and tool arguments for privacy leakage. |
| 17 | 2026 | [From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents](https://arxiv.org/abs/2606.04329) | Studies how untrusted inputs can influence later decisions through memory. |
| 121 | 2026 | [ROGUE: Evaluating Corrigibility Failures in Frontier Computer-Use Agents](https://arxiv.org/abs/2606.00341) | Examines whether agents remain responsive to correction during computer use. |

[Back to index](#paper-index)

## Abilities and evaluation

**What does the evidence establish?**

### Research, software and data

*§§5.2.1–5.2.2* · Which deliverables can an independent evaluator check?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 120 | 2026 | [AutoResearch AI: Towards AI-Powered Research Automation for Scientific Discovery](https://arxiv.org/abs/2605.23204) | Surveys how research workflows connect hypotheses, experiments and validation. |
| 128 | 2026 | [DRBench: A Realistic Benchmark for Enterprise Deep Research](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0ba520d93c3df592c83a611961314c98-Abstract-Conference.html) | Combines public sources and internal records in enterprise research tasks. [Project](https://github.com/ServiceNow/drbench) |
| 115 | 2025 | [PaperBench: Evaluating AI’s Ability to Replicate AI Research](https://proceedings.mlr.press/v267/starace25a.html) | Grades code and experimental results against paper-specific replication criteria. [Project](https://github.com/openai/preparedness/tree/main/project/paperbench) |
| 57 | 2024 | [SWE-bench: Can Language Models Resolve Real-world Github Issues?](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edac78c3e300629acfe6cbe9ca88fb84-Abstract-Conference.html) | Evaluates proposed fixes for issues in existing repositories. [Project](https://github.com/SWE-bench/SWE-bench) |
| 104 | 2025 | [SWE-PolyBench: A multi-language benchmark for repository level evaluation of coding agents](https://arxiv.org/abs/2504.08703) | Extends repository-level evaluation to multiple programming languages. |
| 55 | 2025 | [LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code](https://proceedings.iclr.cc/paper_files/paper/2025/hash/94074dd5a072d28ff75a76dabed43767-Abstract-Conference.html) | Uses new programming tasks to reduce contamination in code evaluation. |
| 21 | 2025 | [SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?](https://arxiv.org/abs/2509.16941) | Tests longer and more complex software changes. |
| 62 | 2025 | [Measuring AI Ability to Complete Long Software Tasks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/85069585133c4c168c865e65d72e9775-Abstract-Conference.html) | Relates success probability to the time humans need for a task. |
| 66 | 2025 | [Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows](https://proceedings.iclr.cc/paper_files/paper/2025/hash/46c10f6c8ea5aa6f267bcdabcb123f97-Abstract-Conference.html) | Requires schema discovery, project context and executable enterprise SQL. [Project](https://github.com/xlang-ai/Spider2) |

### Workplace tasks and services

*§§5.2, 6.2.1* · Is the result a document, a state change or a coordinated workflow?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 151 | 2024 | [TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks](https://arxiv.org/abs/2412.14161) | Tests professional tasks in a simulated company with coworkers and tools. [Project](https://github.com/TheAgentCompany/TheAgentCompany) |
| 98 | 2025 | [GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks](https://arxiv.org/abs/2510.04374) | Compares professional deliverables across occupations. |
| 24 | 2024 | [WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks?](https://arxiv.org/abs/2403.07718) | Evaluates browser agents on routine enterprise tasks. [Project](https://github.com/ServiceNow/WorkArena) |
| 7 | 2024 | [WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0b82662b6c32e887bb252a74d8cb2d5e-Abstract-Datasets_and_Benchmarks_Track.html) | Combines enterprise tasks into plans with dependencies. [Project](https://github.com/ServiceNow/WorkArena) |
| 137 | 2024 | [OfficeBench: Benchmarking Language Agents across Multiple Applications for Office Automation](https://arxiv.org/abs/2407.19056) | Tests work spanning multiple office applications. [Project](https://github.com/zlwang-cs/OfficeBench) |
| 116 | 2024 | [WorkBench: a Benchmark Dataset for Agents in a Realistic Workplace Setting](https://arxiv.org/abs/2405.00823) | Verifies the resulting state after simulated workplace requests. [Project](https://github.com/olly-styles/WorkBench) |
| 69 | 2026 | [Claw-Eval-Live: A Live Agent Benchmark for Evolving Real-World Workflows](https://arxiv.org/abs/2604.28139) | Evaluates evolving workflows drawn from real requests. |
| 131 | 2025 | [OdysseyBench: Evaluating LLM Agents on Long-Horizon Complex Office Application Workflows](https://arxiv.org/abs/2508.09124) | Tests dependencies across documents, messages and calendars. |
| 74 | 2026 | [AgencyBench: Benchmarking the Frontiers of Autonomous Agents in 1M-Token Real-World Contexts](https://arxiv.org/abs/2601.11044) | Studies long workflows with large amounts of context. |
| 77 | 2026 | [JobBench: Aligning Agent Work With Human Will](https://arxiv.org/abs/2605.26329) | Identifies tasks professionals want to delegate. |
| 139 | 2026 | [How Well Does Agent Development Reflect Real-World Work?](https://arxiv.org/abs/2603.01203) | Compares benchmark coverage with the skills used in actual work. |
| 124 | 2025 | [Can LLMs Help You at Work? A Sandbox for Evaluating LLM Agents in Enterprise Environments](https://arxiv.org/abs/2510.27287) | Simulates enterprise work across tools, fragmented information and permissions. |
| 142 | 2025 | [Top of the CLASS: Benchmarking LLM Agents on Real-World Enterprise Tasks](https://openreview.net/notes/edits/attachment?id=qN2f5uqiXK&name=pdf) | Tests whether user requests trigger the intended enterprise workflow. [Project](https://github.com/Miking98/classic_benchmark) |
| 162 | 2024 | [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) | Checks policy compliance and database state in customer service dialogues. [Project](https://github.com/sierra-research/tau-bench) |
| 51 | 2024 | [CRMArena: Understanding the Capacity of LLM Agents to Perform Professional CRM Tasks in Realistic Environments](https://arxiv.org/abs/2411.02305) | Tests customer service, analysis and management tasks in a shared CRM. [Project](https://github.com/SalesforceAIResearch/CRMArena) |
| 52 | 2025 | [CRMArena-Pro: Holistic Assessment of LLM Agents Across Diverse Business Scenarios and Interactions](https://arxiv.org/abs/2505.18878) | Adds sales workflows, multi-turn interactions and confidentiality constraints. |

### Strategy, finance and legal tasks

*§§5.2.3–5.2.5* · How much real authority did the evaluation exercise?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 5 | 2025 | [Vending-Bench: A Benchmark for Long-Term Coherence of Autonomous Agents](https://arxiv.org/abs/2502.15840) | Tracks inventory, pricing and ordering across a simulated business. |
| 41 | 2026 | [YC-Bench: Benchmarking AI Agents for Long-Term Planning and Consistent Execution](https://arxiv.org/abs/2604.01212) | Tests long-term planning and execution in a simulated startup. |
| 176 | 2026 | [RetailBench: Evaluating Long-Horizon Autonomous Decision-Making and Strategy Stability of LLM Agents in Realistic Retail Environments](https://arxiv.org/abs/2603.16453) | Studies strategy stability across repeated retail decisions. |
| 38 | 2026 | [Can LLM Agents Be CFOs? Benchmarking Long-Horizon Resource Allocation in an Uncertain Enterprise Environment](https://arxiv.org/abs/2603.23638v2) | Tests long-horizon resource allocation in a simulated firm. The [first version](https://arxiv.org/abs/2603.23638v1) and the revised evaluation use different model sets. |
| 81 | 2026 | [FinToolBench: Evaluating LLM Agents for Real-World Financial Tool Use](https://arxiv.org/abs/2603.08262) | Tests financial tool selection and use. |
| 185 | 2026 | [FinMCP-Bench: Benchmarking LLM Agents for Real-World Financial Tool Use under the Model Context Protocol](https://arxiv.org/abs/2603.24943) | Examines multi-step financial work through MCP integrations. |
| 126 | 2026 | [BigFinanceBench: A Workflow-Grounded Benchmark for Financial-Research Agents](https://arxiv.org/abs/2606.03829) | Grades sources, assumptions and calculations behind financial conclusions. |
| 22 | 2026 | [Finch: Benchmarking Finance & Accounting across Spreadsheet-Centric Enterprise Workflows](https://aclanthology.org/2026.findings-acl.523/) | Evaluates spreadsheet-centered workflows across files and reporting steps. |
| 71 | 2025 | [LegalAgentBench: Evaluating LLM Agents in Legal Domain](https://aclanthology.org/2025.acl-long.116/) | Grades intermediate steps and outcomes in Chinese legal research tasks. [Project](https://github.com/CSHaitao/LegalAgentBench) |

### Continuity across sessions

*§§5.3, 6.2.3* · What carries over after a pause or an update?

| Ref. | Year | Source | Research focus |
| ---: | ---: | --- | --- |
| 143 | 2024 | [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) | Tests retrieval, reasoning and knowledge updates across conversations. [Project](https://github.com/xiaowu0162/LongMemEval) |
| 48 | 2025 | [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://arxiv.org/abs/2507.05257) | Measures incremental memory use, selective forgetting and retrieval for action. |
| 135 | 2026 | [EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective](https://arxiv.org/abs/2605.18421) | Tests whether stored experience improves later memory behavior. |
| 153 | 2026 | [MemGym: a Long-Horizon Memory Environment for LLM Agents](https://arxiv.org/abs/2605.20833) | Examines long-horizon memory under repeated interactions and changing state. |

[Back to index](#paper-index) · [Reading guide](README.md)
