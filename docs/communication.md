# KRONOS system communication

## 1. Command and data plane

KRONOS is an executive coordination layer, designed to unify project objectives and authorized information sources from a single command channel. The command plane interprets the requested objective and its constraints, identifies the relevant project context, and plans specialist delegation. The data plane carries project state, structured task events, results and review records.

## 2. Message flow (conceptual)

| Step | Participant | Event or artifact |
| --- | --- | --- |
| 1 | Human / KRONOS | Objective, scope, priority and execution constraints |
| 2 | HANDSOFF | Context snapshot and eligible task |
| 3 | AA_BUS | Structured delegation event |
| 4 | Execution agent | Model result or explicit failure |
| 5 | Review function / THEMIS | Evidence and acceptance decision |
| 6 | KRONOS / dashboard | Reconciled state, next action or escalation |

The currently inspected HANDSOFF runner publishes KRONOS snapshot, task eligibility and agent-delegation events and writes a run receipt. The review-to-next-action path above describes the design target rather than a verified complete causal loop.

## 3. Component evidence

- **Event transport:** The private `avatar-ali-command-center` source includes a Node.js event bus that appends timestamped JSONL events, retrieves by type, and counts stored events.
- **Handoff and model delegation:** The source includes a local runner reading KRONOS state, publishing structured task events, requesting local inference through Ollama, and writing a result receipt.
- **Observability:** A React/TypeScript panel polls KRONOS state and presents source, trial and cycle counts.
- **Governance:** Project design includes role and identity separation, acknowledgement, review gates and controlled dispatch. Independent evidence review remains a separate function.

## 4. Reliability boundaries

The inspected prototype is not a durable message broker, a production scheduler or a demonstrated full autonomous control plane. Restart-safe task ownership, durable acknowledgement, writer fencing, causal completion-to-next-event routing and resource reservation require further validation. Missing identity, permission, or evidence should result in a hold rather than silent execution.

## 5. Related repositories

| Repository | Role | Visibility |
| --- | --- | --- |
| KRONOS-portfolio | Public architecture and case study | Public |
| printerx77-hash | Public project overview and examples | Public |
| avatar-ali-command-center | KRONOS panel, HANDSOFF and AA_BUS prototype components | Private |
| avatar-ali | Research and broader project workspace | Private |

Names identify repositories; private repositories are not linked as publicly accessible demos. No internal event payloads, personal data, credentials or raw logs have been published.

[Back to project overview](../README.md)
