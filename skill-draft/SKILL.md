---
name: agent-loop-operations-playbook
description: "Draft skill from X-Intel artifact package: Agent Loop Operations Playbook."
version: 0.1.0
status: draft
---

# Agent Loop Operations Playbook Skill Draft

Use when a source insight needs to become a repeatable operator workflow rather than a passive note.

## Trigger
- A recurring task, incident, or workflow has enough structure to record, replay, triage, or loop.
- The user wants evidence-backed agent work, not a one-shot prompt.

## Steps
1. Define the success condition and safe rollback path.
2. Capture the first run using the package prototype.
3. Require evidence for every claim: logs, screenshots, diffs, source links, or reviewer notes.
4. Apply the stop/escalate rule before looping again.
5. Update the source package with the observed pitfall before promoting this draft.

## Verification
- Prototype packet filled.
- Evidence links attached.
- Decision is promote, pilot again, hold, or retire.

## Pitfalls
- Do not call a template validated before a real trial.
- Do not promote this draft into installed Hermes skills until it has one repeatable success and clear failure modes.
