# Sample Technical Design Reviews

This directory contains gold-standard TDRs or outlines of best practices. They serve as a benchmark for high-quality architectural documentation.

## Characteristics of a "Gold-Standard" TDR:
1. **Clear Problem Statement:** Understands the "Why" before exploring the "How". It explicitly states the business or technical objective.
2. **Alternative Solutions Considered:** Great TDRs explain why certain paths were explicitly rejected. Exploring alternatives proves the final design is optimal.
3. **Data Flows:** Detailed sequence of operations across distributed systems.
4. **Failure Modes:** Explicit identification of component failures. What happens when a DB drops? What if the message queue fills up?
5. **Launch Plan:** Phased rollouts, feature flags, backward compatibility, and rollback procedures.

*(You can add your reference PDF or Markdown TDR documents into this folder to serve as baselines for Claude.)*
