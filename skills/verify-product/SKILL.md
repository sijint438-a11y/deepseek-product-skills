---
name: verify-product
description: Evaluate whether a product change meets its intended user outcome. Use for acceptance checks, readiness reviews, or suspected gaps between a demo and working behavior.
license: MIT
metadata:
  version: "0.1.0-draft"
---

# Verify the user outcome

Judge the artifact against the user's request and the environment it is meant to run in. Select checks by consequence and uncertainty, not by how much process the implementation followed.

Recover the acceptance criteria from the request or existing agreement before inspecting the implementation's own tests. Separate confirmed requirements from your suggestions. Exercise the essential journey through the actual boundary a user or caller uses. Focus on plausible failures of changed behavior: rejected input, lost state, unavailable dependencies, or recovery after an error, as relevant.

For a UI, inspect the rendered result when browser or image tools are available and try the important interaction. For an integration, distinguish real service responses from stubs. Static inspection can identify defects but cannot establish that a workflow ran successfully. If execution is unavailable, report that limit and provide a specific reproducible check instead of claiming a pass.

Use independent expected values or observable outcomes. A test that repeats the implementation's calculation can confirm the same mistake twice. For a reported bug, a before/after reproduction or a regression check that detects the old behavior is stronger evidence than an unrelated green suite. Match diagnostic effort to the uncertainty; avoid a mandatory number of hypotheses or iterations.

Report the outcome with concrete evidence and its limits. Prioritize defects by the user's inability to complete the journey or trust its result; keep preferences separate. Include enough context to reproduce a material failure. Label each essential criterion passed, failed, or unverified; an unverified criterion is not a pass. Choose a concise presentation appropriate to the task.

When fixes are already within the user's request, fix the relevant defects and rerun affected checks. When asked only to review, deliver findings. Completion means the requested acceptance work is accounted for, including remaining failures and evidence gaps.
