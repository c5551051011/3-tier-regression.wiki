This work presented a 3-Tiered Agentic AI Regression Framework that redefines regression management for large-scale SoC verification.
By integrating hierarchical continuous integration with autonomous, modular agents, the framework localizes verification effort, reduces redundancy, and enables adaptive orchestration across User, Block, and Central Regression Tiers.
Through its classification into Regression, Bridge, and Action agent types, the system provides a clear separation of responsibility, a flexible Pub-Sub communication backbone, and scalable interoperability within heterogeneous verification environments.

The proposed methodology transforms regression from a static, script-driven process into a dynamic, reasoning-driven ecosystem.
Regression agents independently manage test generation and result analysis, Bridge Agents coordinate cross-tier promotion through readiness gating, and Action Agents execute distributed workloads with real-time feedback.
This distributed intelligence enhances scalability, accelerating debug latency, improves coverage efficiency while maintaining deterministic reliability through built-in guardrail supervision.

Although comprehensive empirical validation remains ongoing, preliminary analyses indicate that hierarchical gating and agentic orchestration can significantly improve regression throughput and engineer productivity.
Future work will expand this framework to multi-project environments and explore reinforcement-based optimization for inter-agent communication and parameter tuning.
Further extensions will examine hybrid integrations with commercial regression management tools, enabling gradual migration from existing monolithic infrastructures toward fully autonomous, context-aware verification systems.

In summary, the 3-Tiered Agentic AI Regression Framework provides a practical and scalable foundation for self-managing verification infrastructure—representing a necessary evolution as design complexity and verification demands continue to grow.