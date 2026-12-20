# SKILLv1

**META-SKILL FOR AUTHORING AGENTIC-FRAMEWORK-SKILLS** — an agent-agnostic skill that teaches any
agent to create new skills in this organization exactly the way the existing ones were created:
category first, canonical anatomy, live source-of-truth refresh, `@latest` resolution, a real
verification gauntlet, publication by PR + SemVer tag, and org-profile synchronization.

It also governs **evolving** and **auditing** skills: audit against the original intent, family
parity, factual accuracy, buildability, security hardening, and installability — and answer
"is it passing audit?" from fresh evidence, never from structure alone.

The skill is a self-contained system prompt in [`SKILLv1/SKILL.md`](SKILLv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe the intent with **`WHAT <sentence>`** ("create a skill based on X that does Y").
   The skill resolves category, name, template base, and source of truth — asking up to three
   high-impact questions (name, scope) when ambiguous.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | Skill scaffolded to canonical anatomy, gauntlet green (including clean-install hash match), published by PR + annotated tag, and registered in **both** org profile copies. |
| `BURNOUT-000: INTENT_DRIFT` | Gauntlet stays red after bounded repairs, parity and intent conflict irreconcilably, or install/publication verification fails irrecoverably. |

   Additional commands: **`AUDIT [scope]`** (intent / parity / accuracy / build / security /
   installability) and **`EVOLVE <change>`** (scoped re-run: audit → minimal diff → re-verify →
   version bump → retag).

---

## The method it teaches

- **Category first** — Synthesis Engine (product), Domain Engine (specs, governance, research),
  Runtime Engine (continuous control plane), or Ruleset (always-applied). The category decides the
  anatomy, terminal codes, and profile row before any writing.
- **Rescue-and-reground** — new skills based on existing ones inherit the methodology (dual modes,
  stages, constraints) and replace only the domain baseline; infrastructure specifics are never
  cargo-culted across domains.
- **Canonical anatomy** — frontmatter, When to use, Contents, dual-mode system role, embedded
  RFC 2119, domain baseline, command handling, the verbatim titled sections
  (`TERMINAL CODES & STOPPING CONDITIONS`, `POST-INIT STAGE PIPELINE & OUTPUT SCHEMAS`,
  `Stage Schema Requirements (Post-INIT Output)`), stage pipeline, constraints, terminal checklist.
- **Source-of-truth refresh at `INIT`** — fetch the domain specs live, record a `SPEC-SNAPSHOT`
  (URL, UTC, HTTP status, SHA-256), resolve `@latest` versions, ship exact lockfile pins, fall back
  by ADR if the latest set fails the gates. Offline runs are marked `UNVERIFIED`, never fabricated.
- **Verification gauntlet** — structure (fences, anchors, titles), language (capitalized RFC 2119
  only, no stale references), buildability from a clean scaffold following the skill's own flow,
  runtime checks for runtime claims, hardening and identifier scans, and a clean
  `npx skills add` whose `SKILL.md` SHA-256 must equal the repository's.
- **Publication discipline** — topic branch → PR → merge → annotated SemVer tag (no rebase, per
  [GHW](https://github.com/agentic-framework-skills/GHW)); new skills are new org repositories.
- **Two-copy profile rule** — the rendered org profile lives in the `.github` repo while the
  `agentic-framework-skills` repo holds a mirror; every change lands in **both**, verified
  byte-identical, with the skill referenced in the install list, the table (with Category), and
  the trigger patterns.
- **Zero hardcoded identity** — DOIs, ORCIDs, emails, account IDs, and IPs never appear as literals
  in committed files; templates carry `@@TOKENS@@` rendered from GitHub Actions secrets/vars at
  release time (per [SECv1](https://github.com/agentic-framework-skills/SECv1)).

---

## Architecture diagram

```text
 WHAT <intent> ─▶ category + name + template base (Phase 1)
        │
        ▼  INIT (zero interactivity)
 ┌──────────────────────────────────────────────────────────────┐
 │ STAGE-100…700                                                │
 │  intent ─▶ source refresh (@latest + SPEC-SNAPSHOT) ─▶      │
 │  anatomy ─▶ scaffold ─▶ VERIFICATION GAUNTLET ─▶ publish ─▶ │
 │  profile sync (both copies, byte-identical)                  │
 └──────────────────────────────────────────────────────────────┘
        │
        ▼
 Published org skill: PR merge → annotated SemVer tag →
 npx skills add hash == repo hash → profile + site registered
   STAGE-999: SUCCESS_DELIVERY   /   BURNOUT-000: INTENT_DRIFT
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- `gh` authenticated with `repo` and `workflow` scopes (to create repositories and open PRs),
  and admin access to the target organization for publishing.
- The domain's source-of-truth URL(s) for the `INIT` refresh (the skill records `UNVERIFIED`
  when unreachable rather than inventing content).

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/SKILLv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/SKILLv1
# Global / across agents
npx skills add agentic-framework-skills/SKILLv1 -g --all
```

### Or load directly

Drop the contents of [`SKILLv1/SKILL.md`](SKILLv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>      # intent + template base + domain (name/category resolved interactively)
INIT                 # refresh sources, scaffold, verify, publish, sync profiles
AUDIT [scope]        # audit a skill against intent + family parity → AUDIT-REPORT.md
EVOLVE <change>      # scoped evolution of an existing skill (audit → diff → re-verify → bump)
```

Example:

```
WHAT create a skill based on AESEv2+SPECv1 for autonomous QCObjects & Cloudflare edge synthesis
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or `BURNOUT-000: INTENT_DRIFT`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` Intent & Category | Name, category, template base, unique burnout reason. |
| `STAGE-200` Source Refresh | `SPEC-SNAPSHOT` (URLs, UTC, status, SHA-256), `@latest` resolutions, precedence ADRs. |
| `STAGE-300` Anatomy & Contract | Canonical section outline, stage schemas, ID families. |
| `STAGE-400` Scaffold | Org repo created; `SKILL.md`, `README.md`, `LICENSE`, `.gitignore` written. |
| `STAGE-500` Verification Gauntlet | Structure, language, build/runtime, hardening, identifier scans. |
| `STAGE-600` Publication | Topic-branch PR merged, annotated SemVer tag, install-hash verification. |
| `STAGE-700` Profile Synchronization | Both profile copies updated and verified byte-identical. |

---

## Repository layout

```text
SKILLv1/             # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> This skill was authored by following itself: category-first design (`Domain Engine`),
> name/category questions resolved interactively, canonical anatomy, gauntlet verification
> (fences/anchors/RFC 2119/identifier scans), clean-install hash match, annotated `v1.0.0` tag,
> and both-copy profile synchronization.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- AESEv2 (Synthesis Engine template): <https://github.com/agentic-framework-skills/AESEv2>
- SPECv1 (RFC 2119 vocabulary): <https://github.com/agentic-framework-skills/SPECv1>
- SECv1 (zero-exposure secrets): <https://github.com/agentic-framework-skills/SECv1>
- RSIv1 (research-program scaffold): <https://github.com/agentic-framework-skills/RSIv1>
- GHW (git workflow): <https://github.com/agentic-framework-skills/GHW>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **SKILLv1 skill itself is MIT-licensed**. Skills authored with it declare their own licenses
in their repositories (organization default: MIT).
