<sub>🌐 <a href="README.md">中文</a> · <b>English</b></sub>

<!-- sync: v0.4.0 -->

# context-relay

> **A handoff isn't sending a summary — it's the receiver independently returning a receipt: I caught it, I restated it correctly, the artifact didn't drift.** Move context out of one agent's head into dated, verifiable, runtime-agnostic artifacts — so you can swap models, tools, or survive a crashed session and still pick it up.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-green) ![version](https://img.shields.io/badge/v0.4.0-closed-loop-verified-brightgreen)

## What It Solves

In multi-agent work, what gets lost is rarely the raw chat — it's **goals, constraints, acceptance status, and already-rejected options**. Three failures that really happen:

1. Switching tools means re-explaining yourself — identity and standards live only in one conversation.
2. Longer sessions rot the setup — the back half drifts from the original intent.
3. Facts get quietly overwritten, written as "recently" — months later no one can tell if they still hold.

context-relay's answer is not "a bigger window" but **moving memory out of the session into versionable handoff artifacts**.

## The Signature: The Loop Is Verifiable, Not Self-Assessed

The sender ships a HANDOFF; the receiver **independently returns a RECEIPT** — restating goal/constraints/acceptance, reporting artifact-generation reconciliation and capability gaps. Only after the sender checks it line by line is it received:

- `ACCEPTED` / `ACCEPTED_WITH_DRIFT` / `BLOCKED` / `REJECTED`
- No receipt = `PENDING_RECEIPT`; never write "understood"
- Artifacts carry `artifact_revision` + SHA-256; after a crash, `MATCH/DRIFT/MISSING` is judged live — old PASS never applies to a new revision

The process has run a real cross-runtime closed loop: one agent handed the entire story of "how it was created" to another to continue; the receiver restated line by line, the sender recomputed SHA-256 and confirmed a match — **the receipt is verifiable, not a feeling**.

## One-Line Install

```bash
npx skills add iFAi903/context-relay
```

*(Effective once published. The skill body is `SKILL.md` + `references/`.)*

## Core Mechanisms

| Mechanism | What it does |
|---|---|
| Contract-first handoff | Goal / Context / Constraints / Acceptance / Artifact Refs; never just "do the above" |
| One writer per task | Coordinator owns shared state; workers write only their exclusive artifacts |
| Crash-aware reconciliation | artifact_revision + SHA-256; MATCH/DRIFT/MISSING on recovery |
| Independent receiver receipt | Line-by-line restatement required, guarding "persisted ≠ enforced" |
| Boundary metadata never compresses | Permissions / confidentiality / validity / continuation-owner kept as a non-summarizable block |
| Anchor-on-approval | User approval or reusable artifact → same-turn persist "artifact + recipe" |

**Stance**: carry the *live working state and decision chain*, not yet another static doc.

## When to Use / Not

- **Use**: multi-agent parallelism, relay development, resuming across sessions/models, handoff receipts, recovering lost conversations or artifacts.
- **Don't use**: a single-agent one-step task (pure overhead); it does not rebuild your knowledge base — it only moves the minimum context needed to "pick it up".

## File Layout

```
context-relay/
├── SKILL.md            # 12 hard rules + 6-step workflow + minimal checkpoint
├── README.md / README.en.md   # this doc (bilingual, sync-checked)
├── LICENSE             # MIT
├── CHANGELOG.md        # version history and rationale
└── references/
    ├── handoff-template.md    # dispatch / result-pack / reconciliation / receipt templates
    ├── recovery-playbook.md   # cross-runtime forensic manual for finding lost context
    ├── research-basis.md      # paper/standard provenance for each mechanism
    └── evals.md               # 11 minimal regression cases
```

## Verification

`references/evals.md` holds 11 scenarios (parallel research, relay coding, interruption recovery, crash reconciliation, source conflict, read-only boundary, receiver receipt, anchor-on-approval, loss forensics, handoff-cost quantification, boundary-metadata survival). Re-run at least one after every substantive change; any claimed benefit **must be re-verified on unseen task sets**.

## Safety Boundaries

- Passes only the 2–3 sources a task needs; never dumps whole chats or memory bases.
- Read-only tasks produce no reports/temp files; high-sensitivity actions (send, pay, delete) must ask first.
- An agent name in a receipt is a claim, not an identity signature.

## License

MIT — see [LICENSE](LICENSE).
