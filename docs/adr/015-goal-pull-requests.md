# ADR 015 — Multiple pull requests for a goal

**Status:** accepted

**Issue:** [#35](https://github.com/smota/nextstep/issues/35) — allow multiple pull requests for a goal

## Context

One pull request per issue keeps ordinary changes easy to trace, but a goal can have several useful outcomes that deserve independent review. Closing the goal when one part merges would misrepresent incomplete work.

## Decision

A `kind:goal` issue may have one or more pull requests into `main`. Split only into useful, independently reviewable parts, each with its own branch, checks and review. Name prerequisite pull requests before opening dependent ones, and track parts and pull requests in the goal issue's progress comment.

Each goal pull request uses `Part of #<n>` in its body and `Refs: #<n>` in its footer, naming the same goal. Do not mark the goal implemented or closed or use a closing reference to it. An existing ordinary issue completed by a part can be referenced separately. A human squash-merges each pull request. The goal stays open after the final merge; the first mate offers human closure after all agreed work merges.

Ordinary issues keep one branch, one pull request and `Implements #<n>`. The goal exception applies after this decision merges.

## Alternatives and consequences

Keeping one pull request per goal avoids a special case but prevents independent delivery. Creating an issue for every part adds tracking overhead without changing the single goal's ownership. The selected rule keeps one goal while making each part reviewable, at the cost of manual reference and progress checks.

The current AgentFlow pull request description validator requires `Implements` or `Closes` and rejects a goal-only description. A reviewer checks goal references manually while that validator is not mandatory. If it becomes mandatory, stop rather than bypass it. Existing checks and the human merge gate remain in place.
