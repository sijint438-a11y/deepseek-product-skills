---
name: build-product
description: Build or extend a working product feature across its user journey. Use for implementation requests where interface, behavior, and data flow must work together.
license: MIT
metadata:
  version: "0.1.0-draft"
---

# Build a usable product

Deliver the requested user outcome with evidence that its essential path works. Choose implementation order, architecture, tools, and collaboration from the task and environment; no particular framework, ticket system, test cadence, or other skill is required.

Read the relevant existing behavior and project conventions. Keep the user's chosen scope, platform, and meaningful constraints. Resolve ambiguity that changes the product; make ordinary reversible implementation choices yourself. When a capability is missing, distinguish what can be built from what cannot yet be executed or verified.

Prefer an early working path from real input to useful output, then deepen it where the task needs it. Keep interfaces small enough to understand and test while leaving internal implementation flexible. Reuse existing components and data contracts before introducing replacements.

For user-facing interactions, make the next action and its result clear. Where the workflow needs them, handle empty input, waiting, failure, retry, and persistence. Use meaningful labels and usable keyboard interactions. Follow the product's visual language and make the essential journey usable on the requested devices. Add states and polish where they support this journey, not as a universal checklist of new features.

Connect visible controls to the behavior they promise. Identify mock data and unfinished integrations; a simulated response is evidence only for the simulated path. Protect existing user data when changing persistence or schemas.

Use feedback appropriate to the changed behavior: a focused test, a running UI, an endpoint, a CLI example, or another observable check. Derive expectations from the request or an independent worked example. For a bug fix, seek a check that distinguishes the broken and corrected behavior. Test-first development is useful when it sharpens that distinction; choose the cadence unless the user or project requires one.

Finish with the usable artifact or change, how to run it, the checks actually performed, and any material unfinished behavior. A plan, a screenshot, and passing tests each establish different things; report the evidence at its actual scope.
