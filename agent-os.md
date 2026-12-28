# Case study 2 — KUBERA Agent OS

**Bounded AI tool execution with human authority**

Private engineering project · Internal assurance: 27 December 2026

## Problem and approach

An AI agent should not be trusted merely because it can suggest a tool action. I set out to explore controlled execution: define the task, bound the permissible tools, check authority, record observable outcomes and stop or seek review when the execution cannot be justified.

The authorised internal controller inspected the actual bounded model/tool loop, orchestration, permission boundary and evidence guard. At a high level:

**Goal → policy and scope check → permitted tool/model → observation → evidence record → review or stop**

My role focuses on requirements, prioritisation, directing AI-assisted implementation and checking delivery. AI assistants contributed code, testing and review; I do not claim unaided implementation.

## Evidence, not assumptions

- **27 Dec:** private CI completed 649 automated tests successfully in 13.680 seconds. This includes tests with simulated runtime behaviour and safety controls. The authorised controller verified the result; source and logs remain private, so independent external verification is limited.
- This does **not** prove reliable autonomous production operation, every permission path, recovery after all failures or commercial readiness.
- A separate standalone property-record agent v0.2 passed 45 unit/mock tests. These exercise a bounded choice between independent actions, not a live model: one purposeful local model test is planned for 29 Dec and remains pending.

## Public evidence of related skills

The independent [KUBERA n8n postcode evidence automation](https://github.com/kubera-lab/kubera-automations) is public. Its nine logic/API checks passed, and an isolated cloud n8n runtime test verified valid and invalid webhook responses. It is not the Agent OS, contains no private Agent OS code, and is not deployed as a local or public service.

## What I learned

Separate permissions and testable observations from model-generated claims. A passing simulated test is useful engineering evidence, but must not be presented as proof of a live autonomous system. Human ownership, scope limits and verifiable acceptance remain central.
