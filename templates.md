# Artifact Templates

Skeletons for the `docs/` files produced by the `product-design` skill. Copy and fill; keep them short and current.

## docs/brief.md

```markdown
# Brief — <project/feature>

## Goal
<one paragraph: what we are building and why>

## Source material
- PRD / stories / briefing: <link or pasted summary>

## Stack & context (from repo scan)
- Framework / language:
- Package manager:
- Existing Design System: <local / none / external>

## Out of scope
- <explicitly excluded>
```

## docs/discovery.md

```markdown
# Discovery — <project/feature>

## User flow
<step-by-step or simple diagram of the primary flow>

## Open questions → answers
| # | Question | Answer (from user) |
|---|----------|--------------------|
| 1 |          |                    |

## Design System decision
- Chosen: <local DS / user-supplied / open-source: name>
- Why:
- Tokens / fonts / components to reuse:

## Delivery shape
- Backend: <real / fake API for visual only>
- Execution: <sequential / parallel agents>
```

## docs/STATE.md

```markdown
# STATE — <project/feature>

**Phase:** <Intake | Discovery | Planning | Execution | Complete>
**Updated:** <date>

## Plans
| NN | Title | Status | Owner/agent |
|----|-------|--------|-------------|
| 01 |       | done / in-progress / pending | |

## Next action
<the single concrete next step to resume from>

## How to run
<commands to start the app / tests>
```

## docs/plans/NN-title.md

```markdown
# Plan NN — <title>

## Scope (one context window)
<what this unit delivers, end to end>

## Depends on
- <plan NN, or "none">  ← drives parallel vs sequential

## Steps
1.
2.

## Done when
- [ ] <verifiable outcome>
- [ ] tests written + passing
- [ ] test doc written
```

## docs/tests/NN-title.md

```markdown
# Test report — Plan NN <title>

## Tested (automated)
- <case> → pass/fail

## Tested (manual)
- <case>

## NOT tested
- <gap + why>

## What the user should test
1. <path to verify, step by step>

## How to run the tests
<commands>
```
