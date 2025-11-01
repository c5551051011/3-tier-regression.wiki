The proposed framework introduces a multi-agent architecture that organizes verification regression into three hierarchical tiers — User, Block, and Central Regression — and classifies all agents into three distinct types based on their function and communication model:

Regression Type – Responsible for performing and managing regression at each tier.

Bridge Type – Acts as a mediator between regression tiers, enabling hierarchical coordination through a Pub-Sub (publish–subscribe) mechanism.

Action Type – Performs execution, monitoring, or auxiliary actions such as dispatching jobs, handling dependencies, or performing guardrail checks.

This classification provides both modularity and scalability: regression agents focus on tier-specific verification goals, bridge agents synchronize data and control between tiers, and action agents execute concrete tasks in distributed environments.

A. Agent Typology and Communication Model
1) Regression Type Agents

Regression Type Agents form the core verification intelligence of each tier.
They determine which tests to run, how to interpret results, and when to promote or demote testcases.
Examples include:

User Regression Agent – Developer-side sanity regression.

Block Regression Agent – Randomized block-level regression with design-change awareness.

Central Regression Agent – Full-chip integration regression with automated error classification.

These agents do not directly communicate with one another; instead, they register to a Bridge Type Agent (Pub-Sub hub) that mediates their information flow.

2) Bridge Type Agents

Bridge Agents manage communication between regression tiers.
When a lower-tier regression agent (e.g., User Regression Agent) requests connection, it subscribes to its corresponding bridge (e.g., User-Block Agent).
From then on, the bridge can publish updates, receive results, and exchange data with that subscriber asynchronously.

Two major bridge types exist:

User-Block Agent: routes verified or failed tests between user and block levels.

Gate (Block-Central) Agent: promotes high-confidence blocks upward and returns failures downward.

This Pub-Sub structure allows the system to scale gracefully — new regression instances can dynamically attach or detach without affecting global orchestration.

3) Action Type Agents

Action Type Agents handle operational subtasks that support regression and bridge agents.
Typical examples include:

Execution Agent: handles test dispatch, resource allocation, and result collection.

Dependency Agent: ensures environment integrity (license, configuration, toolchain).

Guardrail Agent: monitors system safety, preventing invalid or conflicting operations.

They act as the execution backend of the system and can serve multiple regression tiers concurrently.

B. Hierarchical Architecture and Pub-Sub Interaction

The overall system is organized as a hierarchical network of agents connected through Pub-Sub channels managed by Bridge Agents.
Regression Agents publish test outcomes and state updates to their bridge, which in turn subscribes to updates from adjacent tiers.
This design allows asynchronous, event-driven coordination while keeping each tier logically independent.

               ┌────────────────────────────────────────────┐
               │             Central Regression Agent        │
               │         (Regression Type – Full Chip)       │
               └───────────────▲─────────────────────────────┘
                               │ Publish / Subscribe
                         ┌─────┴────────────────────────────┐
                         │        Gate Agent (Bridge Type)  │
                         │    - Promotes ready blocks       │
                         │    - Routes Central failures     │
                         └─────▲────────────────────────────┘
                               │ Pub / Sub
                  ┌────────────┴─────────────┐
        ┌─────────┴──────────┐     ┌────────┴───────────┐
        │ Block Regression    │     │   Action Agents    │
        │ Agent (Regression)  │◄───►│ (Execution, etc.) │
        └─────────▲───────────┘     └────────▲───────────┘
                  │ Pub/Sub                 │ Support
           ┌──────┴──────────────────────────────────────────────┐
           │       User-Block Agent (Bridge Type)                │
           │ - Receives User registration                        │
           │ - Publishes results to User or Block tiers          │
           └──────▲──────────────────────────────────────────────┘
                  │ Pub/Sub
        ┌─────────┴────────────┐
        │  User Regression     │
        │  Agent (Regression)  │
        └──────────────────────┘





In the extended multi-agent deployment, multiple User Regression Agents (e.g., User1, User2) are instantiated concurrently to represent individual developer environments.
Each user agent subscribes to the User–Block Bridge Agent, which aggregates their updates and publishes validated results to one or more Block Regression Agents (Block A, Block B).
The Block Regression layer manages block-specific randomized regressions, and once stability criteria are met, the Gate Agent promotes verified blocks to the Central Regression Agent for full-chip validation.

A shared pool of Action Agents supports all regression tiers—executing simulations, collecting logs, performing dependency validation, and returning structured telemetry data.
This shared service model allows scalable execution without redundant infrastructure and enables each regression tier to leverage the same compute backend under independent orchestration.

When a User Regression Agent completes a run, it publishes its result to the User-Block Bridge, which subscribes to those updates.
The bridge then promotes passing tests to the Block Regression Agent or returns failures for re-validation.
Similarly, the Gate Agent subscribes to Block-level status updates; when a block achieves a defined pass-rate threshold, the gate automatically publishes promotion events to the Central Regression Agent.
Conversely, central-level failures are published downward for localized re-verification.

This Pub-Sub event model eliminates hard-coded dependencies between tiers, allowing elastic scaling, parallel regression, and fault isolation.

C. Integration of Action Agents

All Regression and Bridge Agents rely on a shared pool of Action Agents.
These agents expose standardized service interfaces such as execute(testcase), collect(logs), or validate(environment).
Because Action Agents are stateless and reusable, the system can scale horizontally by simply spawning additional instances to meet computational demand.

D. System Benefits

Scalability: Dynamic agent registration via Pub-Sub enables distributed regression across multiple environments.

Modularity: Each agent type has a clear, isolated responsibility and can be upgraded or replaced independently.

Context-Aware Execution: Bridge Agents preserve hierarchical context and ensure only relevant data flows upward or downward.

Fault Tolerance: If a Regression Agent fails, Bridge Agents continue routing other tiers uninterrupted.

Reduced Human Intervention: Automatic promotion, demotion, and rerun logic significantly lower management overhead.

E. Summary

By classifying all components into Regression, Bridge, and Action agent types, the 3-Tiered Regression Framework achieves a flexible and event-driven design.
The Pub-Sub-based Bridge Agents transform regression management from static scripting into autonomous, reactive coordination, enabling real-time adaptation to design changes and regression outcomes.
This modular architecture lays the foundation for scalable, intelligent, and self-managing verification infrastructures that evolve alongside complex SoC projects.