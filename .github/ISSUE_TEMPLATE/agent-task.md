---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The documented Partner API contract and CHANGELOG.md.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Protobuf (`buf`), `wink.partner.v1.*` and `wink.grpc.v1`.

**Verify with:**
- `buf lint` and `buf breaking` against the previous tag

**Constraints for this repository:**
- This repository is a read-only mirror of the contract sources behind the Partner gRPC API. Contract changes are made upstream and synced here: use this tracker for contract questions, but do not hand-edit `proto/`.
- Each tag is a public wire contract that integrators pin to: never rewrite or retag history.
- Documentation, CONTRIBUTING and CHANGELOG fixes are fine.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
