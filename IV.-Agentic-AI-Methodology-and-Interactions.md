The intelligence of the proposed 3-Tiered Regression Framework is realized through an Agentic AI layer that enables autonomous decision-making, adaptive learning, and inter-agent collaboration.
Each agent functions as an independent reasoning unit that perceives contextual information, plans actions based on local and shared knowledge, and communicates through standardized Pub–Sub interfaces coordinated by bridge agents.
This design transforms regression management from a static orchestration model into an adaptive, reasoning-driven ecosystem.

A. Design Principles

The behavior of all agents follows three guiding principles:

Autonomy: Each agent operates independently, interpreting regression state and selecting appropriate actions without centralized control.

Collaboration: Agents cooperate through event-driven Pub–Sub communication managed by bridge agents, allowing asynchronous information exchange.

Adaptivity: Agents continuously adjust decision parameters based on regression feedback, coverage evolution, and error classification outcomes.

These principles collectively enable a self-organizing verification flow that evolves with the design and regression context.

<html>
<body>
<!--StartFragment--><h3 data-start="1528" data-end="1566"><strong data-start="1532" data-end="1566">B. Internal Agent Architecture</strong></h3>
<p data-start="1568" data-end="1680">Each agent is structured into five modular layers that collectively enable perception, reasoning, and execution:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Layer | Function
-- | --
Perception Layer | Gathers inputs such as regression logs, commit diffs, and coverage data.
Knowledge Layer | Stores historical regression outcomes, test dependency graphs, and performance metrics.
Reasoning Layer | Applies heuristic or learned policies to interpret context and infer next actions.
Decision Layer | Translates reasoning outputs into concrete operations or event publications.
Execution Layer | Interfaces with Action Type agents to perform job dispatch, analysis, or re-execution.

</div></div>
<p data-start="2264" data-end="2397">This layered design supports extensibility, allowing rule-based heuristics to evolve into learning-based inference modules over time.</p><!--EndFragment-->
</body>
</html>


C. Learning and Adaptation

Agents employ adaptive control mechanisms that evolve from deterministic to data-driven behavior.
Initially, rule-based heuristics (e.g., fixed thresholds or coverage goals) guide operation.
As historical data accumulates, these heuristics are refined through reinforcement-style feedback.
For instance, a Design Change Agent adjusts its test selection weights based on previous correlation between RTL modifications and failure outcomes, while a Coverage Agent updates seed mutation policies to maximize coverage delta.
Periodic synchronization across bridge agents ensures that regression-level metrics such as pass rate variance, failure frequency, and test flakiness are propagated to all connected tiers, facilitating global optimization.



D. Multi-Agent Interaction Workflow

Agents operate under an event-driven reasoning loop coordinated through Pub–Sub bridges.
A typical sequence proceeds as follows:

User Regression Agent publishes commit and result events to the User–Block Bridge Agent.

The Block Regression Agent subscribes to these updates, triggers relevant sub-agents (Design Change, Testcase Generation, Coverage), and publishes progress reports.

When the Gate Agent detects that block-level readiness thresholds are met, it promotes verified test sets to the Central Regression Agent.

The Central Regression Agent executes full-chip verification and sends error logs to the Error Classification Agent, which categorizes issues as common or block-specific.

Classified results are routed downward through the same Pub–Sub channels, enabling localized retest and hotfix validation.

This cyclic communication forms a closed adaptive feedback loop, ensuring continuous refinement of regression coverage and debug efficiency.

E. Agentic Reasoning Example

Consider an RTL modification in a communication interface module.
The Design Change Agent identifies the impacted interfaces and retrieves associated test dependencies from its knowledge store.
The Reasoning Layer ranks testcases based on prior failure correlation, selects high-impact candidates, and delegates execution to the Execution Agent.
The Coverage Agent evaluates coverage gain; if improvements are below expectation, seed generation heuristics are adjusted automatically.
Once a stable pass rate is achieved, the Gate Agent publishes promotion events to the Central Tier, initiating integrated validation.

This reasoning process exemplifies the self-directed nature of agents, where each component contributes localized intelligence to a collective verification goal.

F. Guardrail and Reliability Mechanisms

To ensure robust and predictable operation, dedicated Guardrail Agents monitor system metrics such as error recurrence rate, test instability, and latency anomalies.
If inconsistent promotion or oscillating pass rates are detected, the guardrails temporarily override agent autonomy and revert operations to deterministic safe modes.
This safeguard preserves operational integrity even as adaptive components evolve dynamically.

G. Summary

The Agentic AI methodology introduces reasoning capability into regression automation.
By embedding perception, knowledge, and decision-making into each agent, the framework enables hierarchical regression systems to function as autonomous yet coordinated verification entities.
Through continuous feedback and adaptive learning, the agents collectively enhance coverage efficiency, debug accuracy, and resource utilization while maintaining deterministic reliability under supervision of guardrail mechanisms.







