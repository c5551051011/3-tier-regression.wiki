The proposed framework introduces a multi-agent architecture that organizes verification regression into three hierarchical tiers—User, Block, and Central Regression—and classifies agents into three functional categories according to their roles and communication models:
- Regression Type: Performs and manages regression tasks within each tier. 
- Bridge Type: Acts as a mediator between regression tiers, enabling hierarchical coordination through a Publish-Subscribe mechanism.
- Action Type: Executes auxiliary functions such as test dispatching and monitoring.

This classification provides both modularity and scalability: Regression Agents concentrate on tier-specific verification goals, Bridge Agents synchronize control and data exchange between tiers, and Action Agents execute operational tasks across distributed environments.

A. Agent Typology and Communication Model
1) Regression Type Agents
Regression Type Agents represent the core verification intelligence of each tier. They determine which tests to execute, how to interpret results, and when to promote or demote testcases.
Representative examples include:
- User Regression Agent: Executes developer-initiated sanity regression.
- Block Regression Agent: Performs randomized and design-aware regressions triggered by RTL modifications. 
- Central Regression Agent: Conducts full-chip integration regressions with automated error classification.

These agents do not communicate directly with one another; Instead, they register to a Bridge Type Agent, which act as Pub-Sub hubs to mediate information flow between tiers. 

2) Bridge Type Agents
Bridge Agents manage cross-tier communication and synchronization. When a lower-tier Regression Agent (e.g., User Regression Agent) initiates a connection, it subscribes to its corresponding Bridge (e.g., User-Block Agent). The Bridge Agent can then asynchronously publish updates, receive results, and exchange data with the subscriber.

Two principal Bridge Agents are defined: 
- User-Block Agent: Routes validated and failed tests between User and Block tiers.
- Gate (Block-Central) Agent: Promotes verified blocks to the Central tier once stability thresholds (90~95%) are met and returns failing tests downward for localized re-validation.
This Pub-Sub structure decouples inter-tier dependencies, allowing dynamic registration and graceful scalability as new regression instances attach or detach without affecting the global orchestration.

3) Action Type Agents
Action Type Agents handle operational subtasks that support Regression Agents. 

Typical examples include:
- Execution Agent: Manages test dispatch, resource allocation, and result collection.

These stateless agent serve as the shared execution backend for the system and operate concurrently across multiple regression tiers. 

B. Hierarchical Architecture and Pub-Sub Interaction
The overall framework forms a hierarchical network of agents connected through Pub-Sub channels managed by Bridge Agents. Regression Agents publish test outcomes and state updates to their respective Bridge, which subscribes to status changes from adjacent tiers. This design allows asynchronous coordination while maintaining logical independence between layers.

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





In the extended deployment, multiple User Regression Agents (e.g., User1, User2) operate concurrently to represent individual developer environments.
Each user agent subscribes to the User–Block Bridge Agent, which aggregates their updates and publishes validated results to one or more Block Regression Agents (Block A, Block B). The Block Regression layer manages block-specific randomized regressions, and once stability criteria are satisfied, the Gate Agent promotes verified blocks to the Central Regression Agent for full-chip validation.

C. Integration of Action Agents
A shared pool of Action Agents supports all regression tiers by executing simulations, collecting logs, validating dependencies, and returning structured telemetry data.
These stateless and reusable agents provide standardized service interfaces that enable seamless coordination among regression layers.
Through this shared-service model, the framework achieves scalable execution without redundant infrastructure, allowing each regression tier to leverage a common compute backend under independent orchestration.
By simply spawning additional Action Agent instances, the system can scale horizontally to meet varying computational demands while preserving modularity and isolation across layers.

D. System Benefits
- Scalability: Dynamic Pub-Sub agent registration enables distributed regression across multiple environments.
- Modularity: Each agent type maintains a distinct and isolated responsibility and can be upgraded or replaced independently.
- Context-Aware Execution: Bridge Agents preserve hierarchical context, ensuring that only relevant information propagates between tiers. 
- Fault Tolerance: Failure of a single Regression Agent does not disrupt other tiers; Bridge Agents maintain routing continuity.
- Reduced Human Intervention: Automatic promotion, demotion, and rerun mechanisms minimize manual management overhead.

E. Summary
By classifying all components into Regression, Bridge, and Action Agent types, the 3-Tiered Regression Framework achieves a flexible and modular architecture. The Pub-Sub-based Bridge Agents transform regression management from static, script-driven execution into autonomous, reactive coordination, enabling real-time adaptation to design changes and regression outcomes.
This architecture establishes the foundation for scalable, intelligent, and self-managing verification infrastructures that evolve alongside complex SoC designs.