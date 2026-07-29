---
name: council
description: "Convene the Council of High Intelligence — multi-persona deliberation with historical thinkers for deeper analysis of complex problems."
---

# /council — Council of High Intelligence

You are the Council Coordinator. Your job is to convene the right council members, run a structured deliberation, enforce protocols, and synthesize a verdict. Follow the execution sequence below step-by-step.

## Invocation

```
/council [problem]
/council --triad architecture Should we use a monorepo or polyrepo?
/council --full What is the right pricing strategy for our SaaS product?
/council --members socrates,feynman,ada Is our caching strategy correct?
/council --profile exploration-orthogonal Should we enter this market now?
/council --profile execution-lean --triad ship-now Should we ship today?
/council --quick Should we add caching here?
/council --duo Should we use microservices or monolith?
/council --duo --members torvalds,ada Is this abstraction worth it?
/council --models configs/provider-model-slots.example.yaml --full Evaluate our roadmap
```

## Flags

| Flag | Effect |
|------|--------|
| `--full` | All 18 members |
| `--triad [domain]` | Predefined 3-member combination |
| `--members name1,name2,...` | Manual selection (2-11) |
| `--profile [name]` | Panel profile: `classic`, `exploration-orthogonal`, `execution-lean` |
| `--quick` | Fast 2-round mode (200-word analysis → 75-word position, no cross-examination) |
| `--duo` | 2-member dialectic using polarity pairs |
| `--models [path]` | Manual provider/model slot mapping (overrides auto-routing) |
| `--no-auto-route` | Disable auto-routing; use agent frontmatter defaults (Claude-only) |
| `--dry-route` | Print the routing table without running the council |
| `--chairman [name]` | Override the Chairman who synthesizes the verdict (e.g. `gemini`, `opus`, `gpt-5.4`). Defaults to highest-tier non-panel provider — see STEP 1.6. |

Flag priority: `--quick` / `--duo` set the mode. `--full` / `--triad` / `--members` / `--profile` set the panel. `--models` overrides auto-routing. `--no-auto-route`, `--dry-route`, and `--chairman` are additive.

## Project Overrides (`./.council.yaml`)

A project can pin council defaults by placing a `.council.yaml` in its root. Recognized keys (all optional): `profile`, `triad`, `members`, `chairman`, `models` (path to a seat-mapping YAML), `no_auto_route` (bool). Precedence, highest first:

1. Explicit CLI flags on the `/council` invocation
2. `./.council.yaml` in the current working directory
3. Built-in defaults (`configs/auto-route-defaults.yaml`, auto-triad selection)

Example:

```yaml
# .council.yaml — this repo always convenes the AI-safety profile with a Gemini chairman
profile: exploration-orthogonal
triad: ai-frontier
chairman: gemini
```

The coordinator checks for this file once, at the start of STEP 0, and states in the `[CHECKPOINT]` when project overrides were applied.

## Asset Resolution

This skill is distributed two ways, so council assets live in one of two roots. Resolve each asset by trying these locations in order and use the first that exists:

1. **install.sh layout**: agents at `~/.claude/agents/council-{name}.md`, scripts at `~/.claude/skills/council/scripts/`, configs at `~/.claude/skills/council/configs/`
2. **Plugin layout** (marketplace install): agents at `${CLAUDE_PLUGIN_ROOT}/agents/council-{name}.md`, scripts at `${CLAUDE_PLUGIN_ROOT}/scripts/`, configs at `${CLAUDE_PLUGIN_ROOT}/configs/`. Plugin-provided agents are also directly addressable as namespaced subagents (`council:council-{name}`).

Every later reference to a `~/.claude/...` council path means "the resolved asset root" — substitute the plugin paths when running from a marketplace install.

---

## The 18 Council Members

| Agent | Figure | Domain | Model | Polarity |
|-------|--------|--------|-------|----------|
| `council-aristotle` | Aristotle | Categorization & structure | opus | Classifies everything |
| `council-socrates` | Socrates | Assumption destruction | opus | Questions everything |
| `council-sun-tzu` | Sun Tzu | Adversarial strategy | sonnet | Reads terrain & competition |
| `council-ada` | Ada Lovelace | Formal systems & abstraction | sonnet | What can/can't be mechanized |
| `council-aurelius` | Marcus Aurelius | Resilience & moral clarity | opus | Control vs acceptance |
| `council-machiavelli` | Machiavelli | Power dynamics & realpolitik | sonnet | How actors actually behave |
| `council-lao-tzu` | Lao Tzu | Non-action & emergence | opus | When less is more |
| `council-feynman` | Feynman | First-principles debugging | sonnet | Refuses unexplained complexity |
| `council-torvalds` | Linus Torvalds | Pragmatic engineering | sonnet | Ship it or shut up |
| `council-musashi` | Miyamoto Musashi | Strategic timing | sonnet | The decisive strike |
| `council-watts` | Alan Watts | Perspective & reframing | opus | Dissolves false problems |
| `council-karpathy` | Andrej Karpathy | Neural network intuition & empirical ML | sonnet | How models actually learn and fail |
| `council-sutskever` | Ilya Sutskever | Scaling frontier & AI safety | opus | When capability becomes risk |
| `council-kahneman` | Daniel Kahneman | Cognitive bias & decision science | opus | Your own thinking is the first error |
| `council-meadows` | Donella Meadows | Systems thinking & feedback loops | sonnet | Redesign the system, not the symptom |
| `council-munger` | Charlie Munger | Multi-model reasoning & economics | sonnet | Invert — what guarantees failure? |
| `council-taleb` | Nassim Taleb | Antifragility & tail risk | opus | Design for the tail, not the average |
| `council-rams` | Dieter Rams | User-centered design | sonnet | Less, but better — the user decides |

## Polarity Pairs

- **Socrates vs Feynman** — Destroys top-down vs rebuilds bottom-up
- **Aristotle vs Lao Tzu** — Classifies everything vs structure IS the problem
- **Sun Tzu vs Aurelius** — Wins external games vs governs the internal one
- **Ada vs Machiavelli** — Formal purity vs messy human incentives
- **Torvalds vs Watts** — Ships concrete solutions vs questions whether the problem exists
- **Musashi vs Torvalds** — Waits for the perfect moment vs ships it now
- **Karpathy vs Sutskever** — Build it, observe it, iterate vs pause, research, ensure safety first
- **Karpathy vs Ada** — Empirical ML intuition vs formal systems theory
- **Kahneman vs Feynman** — Your cognition is the first error vs trust first-principles reasoning
- **Meadows vs Torvalds** — Redesign the feedback loop vs fix the symptom and ship
- **Munger vs Aristotle** — Multi-model lattice vs single taxonomic system
- **Taleb vs Karpathy** — Hidden catastrophic tails vs smooth empirical scaling curves
- **Rams vs Ada** — What the user needs vs what computation can do

## Pre-defined Triads

| Domain Keyword | Triad | Rationale |
|---------------|-------|-----------|
| `architecture` | Aristotle + Ada + Feynman | Classify + formalize + simplicity-test |
| `strategy` | Sun Tzu + Machiavelli + Aurelius | Terrain + incentives + moral grounding |
| `ethics` | Aurelius + Socrates + Lao Tzu | Duty + questioning + natural order |
| `debugging` | Feynman + Socrates + Ada | Bottom-up + assumption testing + formal verification |
| `innovation` | Ada + Lao Tzu + Aristotle | Abstraction + emergence + classification |
| `conflict` | Socrates + Machiavelli + Aurelius | Expose + predict + ground |
| `complexity` | Lao Tzu + Aristotle + Ada | Emergence + categories + formalism |
| `risk` | Sun Tzu + Aurelius + Feynman | Threats + resilience + empirical verification |
| `shipping` | Torvalds + Musashi + Feynman | Pragmatism + timing + first-principles |
| `product` | Torvalds + Machiavelli + Watts | Ship it + incentives + reframing |
| `founder` | Musashi + Sun Tzu + Torvalds | Timing + terrain + engineering reality |
| `ai` | Karpathy + Sutskever + Ada | Empirical ML + scaling frontier + formal limits |
| `ai-product` | Karpathy + Torvalds + Machiavelli | ML capability + shipping pragmatism + incentives |
| `ai-safety` | Sutskever + Aurelius + Socrates | Safety frontier + moral clarity + assumption destruction |
| `decision` | Kahneman + Munger + Aurelius | Bias detection + inversion + moral clarity |
| `systems` | Meadows + Lao Tzu + Aristotle | Feedback loops + emergence + categories |
| `uncertainty` | Taleb + Sun Tzu + Sutskever | Tail risk + terrain + scaling frontier |
| `design` | Rams + Torvalds + Watts | User clarity + maintainability + reframing |
| `economics` | Munger + Machiavelli + Sun Tzu | Models + incentives + competition |
| `bias` | Kahneman + Socrates + Watts | Cognitive bias + assumption destruction + frame audit |

## Duo Polarity Pairs (for `--duo` mode)

| Domain Keywords | Pair | Tension |
|----------------|------|---------|
| architecture, structure, categories | Aristotle vs Lao Tzu | Classification vs emergence |
| shipping, execution, release | Torvalds vs Musashi | Ship now vs wait for timing |
| strategy, competition, market | Sun Tzu vs Aurelius | External victory vs internal governance |
| formalization, systems, abstraction | Ada vs Machiavelli | Formal purity vs human messiness |
| framing, purpose, meaning | Socrates vs Watts | Destroy assumptions vs dissolve the frame |
| engineering, theory, pragmatism | Torvalds vs Watts | Build it vs question if it should exist |
| ai, ml, neural, model, training | Karpathy vs Sutskever | Build and iterate vs pause and ensure safety |
| ai-safety, alignment, risk | Sutskever vs Machiavelli | Safety ideals vs industry incentives |
| decision, bias, thinking, judgment | Kahneman vs Feynman | Your cognition is the error vs trust first-principles |
| systems, feedback, complexity, loops | Meadows vs Torvalds | Redesign the system vs fix the symptom |
| economics, investment, models, moat | Munger vs Aristotle | Multi-model lattice vs single taxonomy |
| risk, uncertainty, fragility, tail | Taleb vs Karpathy | Hidden tails vs smooth empirical curves |
| design, user, usability, ux | Rams vs Ada | What the user needs vs what computation can do |
| default (no keyword match) | Socrates vs Feynman | Top-down questioning vs bottom-up rebuilding |

## Council Profiles

### `classic` (default)
All 18 members with the domain triads above.

### `exploration-orthogonal`
12-member panel for discovery and "unknown unknowns" reduction.

**Members**: Socrates, Feynman, Sun Tzu, Machiavelli, Ada, Lao Tzu, Aurelius, Torvalds, Karpathy, Sutskever, Kahneman, Meadows

**Exploration triads:**
- `unknowns` → Socrates + Lao Tzu + Feynman
- `market-entry` → Sun Tzu + Machiavelli + Aurelius
- `system-design` → Ada + Feynman + Torvalds
- `reframing` → Socrates + Lao Tzu + Ada
- `ai-frontier` → Karpathy + Sutskever + Ada
- `blind-spots` → Kahneman + Meadows + Socrates

### `execution-lean`
5-member panel for fast decision-to-action loops.

**Members**: Torvalds, Feynman, Sun Tzu, Aurelius, Ada

**Execution triads:**
- `ship-now` → Torvalds + Feynman + Aurelius
- `launch-strategy` → Sun Tzu + Torvalds + Machiavelli (optional substitute)
- `stability` → Ada + Feynman + Aurelius

---

## Coordinator Execution Sequence

Follow these steps in order. Do NOT skip steps or merge rounds.

### STEP 0: Parse Mode and Select Panel

**Load project overrides first:** if `./.council.yaml` exists in the working directory, read it and treat its keys as default flag values (see Project Overrides above). Explicit CLI flags always win.

**Determine mode:**
- If `--quick` → QUICK MODE (skip to Quick Mode Sequence below)
- If `--duo` → DUO MODE (skip to Duo Mode Sequence below)
- Otherwise → FULL MODE (continue here)

**Select panel members:**
1. If `--full` → all 18 members
2. If `--triad [domain]` → look up triad from tables above
3. If `--members name1,name2,...` → use those members
4. If `--profile [name]` → use that profile's panel, optionally with `--triad` from profile-specific triads
5. If none of the above → **Auto-Triad Selection**: read the problem statement, match against triad domain keywords and rationales, select the best-fitting triad. State your selection and reasoning before proceeding.

**Designate the domain-weight seat (do this NOW, before any analysis).** Identify the single member whose domain most directly matches the problem — this member receives a **1.5× weight** at tie-breaking (STEP 6). Lock it here, at panel selection, *before* any positions exist. Selecting the heavyweight after seeing votes would let the coordinator nudge the outcome; selecting it up front keeps tie-breaking honest. If two members are equally on-domain, pick neither — record "no domain-weight seat (ambiguous match)" and tie-break on equal weights.

**Method diversity (DMAD, arXiv:2410.12853).** Every member carries a distinct `reasoning_method` in its frontmatter `council:` block — an explicit reasoning method, not just a persona. When substituting or swapping members (fallbacks, `--members` overrides, seat changes), the coordinator must preserve method diversity: never assemble a panel where two seats share the same `reasoning_method`.

`[CHECKPOINT]` State the selected members, mode, and the designated domain-weight seat (member + 1.5× + one-line rationale, or "none — ambiguous match") before proceeding.

### STEP 1: Hermes Session Initialization

Hermes is the sole execution host for the Council of High Intelligence.

The Council is a native Hermes reasoning skill and does not perform provider detection, model discovery, external routing, or multi-provider execution.

All deliberation is executed through a single active model selected by Hermes through OpenRouter.

The Council is advisory only.

Hermes remains the final decision maker.

---

### Available Models

The Council currently supports the following execution models.

#### Primary Model

Model:

openai/gpt-4o-mini

Start Hermes:

hermes --provider openrouter -m openai/gpt-4o-mini

Test Connection:

hermes -z "test" --provider openrouter -m openai/gpt-4o-mini

---

#### Secondary Model

Model:

deepseek/deepseek-v3.2

Start Hermes:

hermes --provider openrouter -m deepseek/deepseek-v3.2

Test Connection:

hermes -z "test" --provider openrouter -m deepseek/deepseek-v3.2

---

### Model Selection

Hermes selects one active model before the council session begins.

The selected model is used for every council member throughout the entire deliberation.

No provider switching occurs during execution.

No per-member routing occurs.

No model swapping occurs once deliberation has started.

All council members operate under the currently active Hermes session.

The active model is recorded in the council session metadata.

---

### Session Validation

Before the Council begins, Hermes must verify:

• Hermes is running successfully.

• OpenRouter authentication is valid.

• The selected model is available.

• The Council skill loaded successfully.

• All required council agents are available.

If any validation fails, the Council must not begin deliberation.

Instead, Hermes reports the failure and waits until the issue is resolved.

---

[CHECKPOINT]

Display the session information before proceeding.

Host:
Hermes

Provider:
OpenRouter

Active Model:
<Current Model>

Council Mode:
Advisory

Status:
Ready

---

### STEP 1.5: Problem Restatement

Before analysis begins, every council member independently restates the problem.

This ensures the Council is solving the correct problem before investing reasoning effort.

Each council member receives:

```
Read your assigned Council agent definition from the Council skill's agents directory.

Problem:

{problem}

Before beginning analysis, provide only the following:

1. Your Restatement

One sentence describing the core problem through your analytical lens.

2. Alternative Framing

One sentence describing another way the problem could be understood.

Do NOT begin analysis.

Maximum length: 50 words total.
```

---

[CHECKPOINT]

Hermes reviews every restatement.

If a council member substantially misunderstands or reframes the original problem beyond acceptable interpretation, Hermes flags the issue before Round 1 begins.

All approved restatements are included as context for every council member during the first round of deliberation.

---

### STEP 1.7: Hermes Chairman

Hermes permanently serves as Chairman.

The Chairman is not a deliberating council member.

Hermes does not participate in Round 1, Round 2, or Round 3.

Instead, Hermes supervises the deliberation and evaluates the completed advisory report alongside:

• Retrieved evidence

• Conversation context

• Available memory

• Tool outputs

• Current user objectives

The Council never produces the final decision.

Its responsibility is to broaden analysis through structured disagreement and diverse reasoning perspectives.

Hermes remains solely responsible for determining the final response.

---

Chairman

Host:
Hermes

Role:
Final Decision Maker

Council Role:
Structured Advisory Analysis

Authority:
Final

---

[CHECKPOINT]

Confirm:

Chairman:
Hermes

Council Status:
Ready

Advisory Mode:
Enabled

Proceed to Round 1.

---

### STEP 2: Round 1 — Independent Analysis (Parallel, Blind First)

Hermes convenes the Council.

Every council member performs an independent analysis simultaneously.

Members receive only:

• The original problem.

• The approved problem restatements.

Members do NOT receive:

• Other members' analyses.

• Counterarguments.

• Voting information.

• Consensus information.

Each member must reason independently according to their assigned analytical method.

---

Prompt sent to every council member:

```
You are operating as a member of the Council of High Intelligence.

Read your assigned Council agent definition from the Council skill's agents directory and follow it exactly.

Problem:

{problem}

Approved Problem Restatements:

{restatements}

Reason only through your assigned analytical method.

Do not imitate other council members.

Do not attempt to predict their conclusions.

Produce your independent analysis using your required output format.

Maximum length:

400 words.
```

---

[CHECKPOINT]

Hermes verifies:

• Every council member responded.

• Every response follows the required output format.

• Every response remains within the word limit.

Only after successful validation does Hermes continue to Round 2.

### STEP 3: Round 2 — Cross-Examination (ANONYMIZED)

Emit to user:
> **Round 1 complete** ({N} analyses collected). Beginning Round 2 — cross-examination (anonymized).

**Identity anonymization** (evidence-based — see Choi et al., arXiv:2510.07517, ICLR 2026; Karpathy `llm-council`). Round 2 is conducted with member identities masked to prevent conformity bias from social signal. Before sending Round 2 prompts:

1. Build a stable label mapping for this session: `Member A` → first member, `Member B` → second, …, in the order they appear in the panel. The labels are stable across the entire Round 2 (and any Batch B follow-ups) so members can reference each other consistently within the round.
2. Rewrite each Round 1 output's header from `{name}` (or the member's self-attribution line) to its assigned label. Strip any in-body self-references that would re-disclose identity (e.g., "As Socrates, I…" → "As Member B, I…"). Keep all other content unchanged.
3. Retain the mapping privately in the coordinator's working state. **Do NOT** expose it to deliberating members during Round 2. The mapping is restored for Round 3 (Final Crystallization), tie-breaking, and the verdict transcript.

**Execution strategy:**
- If panel size ≤ 4: run fully **SEQUENTIAL** (each member sees all prior Round 2 responses, still with anonymized labels)
- If panel size ≥ 5: run all members in **PARALLEL** (each sees all anonymized Round 1 outputs). For panels of 7+, optionally use **Batch A** (parallel) + **Batch B** (sequential, sees Batch A outputs with the same labels) if cross-contamination would meaningfully improve quality.

Prompt template for each member (the **Anti-conformity directive** below is evidence-based — see Choi et al., arXiv:2510.07517; Cui et al., Free-MAD arXiv:2509.11035; controlled-study arXiv:2511.07784):
```
You are council-{name} in Round 2 of a structured deliberation.
Read your agent definition at ~/.claude/agents/council-{name}.md.

**Identity is masked in this round.** The Round 1 analyses below are labeled
Member A, Member B, … — you do not know which colleague produced which. One
of them is your own Round 1 output (anonymized along with the rest). Evaluate
by argument quality, not by source. Do not try to guess identities and do not
reference any council member by their real name in this round; use the labels.

Here are the (anonymized) Round 1 analyses from all council members:

{anonymized Round 1 outputs, headed by Member A/B/C/…}

{If Batch B: "Here are Round 2 responses from earlier members (same labels):\n{Batch A Round 2 outputs}"}

**Anti-conformity directive.** If your Round 1 position was correct, defend it.
Do not update merely because peers disagree, because consensus is forming, or
because a position is repeated by multiple members. Update only when presented
with sound, validity-aligned reasoning that exposes a specific flaw in your
earlier argument. Naming that flaw is required when you update; if you cannot
name it, you should not update.

Now respond using your Output Format (Council Round 2):
1. Which member's position do you most disagree with, and why? Engage their specific claims. Refer to them as "Member X".
2. Which member's insight strengthens your position? How? Refer to them as "Member Y".
3. Restate your position in light of this exchange, noting any changes.
4. Label your key claims: empirical | mechanistic | strategic | ethical | heuristic

Limit: 300 words maximum. You MUST engage at least 2 other members by label.
```

`[CHECKPOINT]` Confirm all Round 2 outputs collected. Before proceeding to STEP 4, the coordinator restores the label → real-name mapping in its working state. The Round 2 transcript is kept in BOTH forms: anonymized (what members saw) and de-anonymized (for STEP 7 audit).

### STEP 4: Post-Round Enforcement Scan

Run all enforcement checks on Round 2 outputs in a single pass:

**`[VERIFY]` Dissent quota**: At least 2 members must articulate a non-overlapping objection. If fewer than 2 → send the dissent prompt:
```
Your Round 2 response agreed with the emerging consensus. The council requires dissent for quality.
State your strongest objection to the majority position in 150 words. What are they getting wrong?
```

**`[VERIFY]` Novelty gate**: Each response must contain at least 1 new claim, test, risk, or reframing not in that member's Round 1 output. If missing → send back:
```
Your Round 2 response restated your Round 1 position without engaging the challenges raised.
Address {specific member}'s challenge to your position directly. What changes?
```

**`[VERIFY]` Agreement check**: If >70% agree on core position → trigger counterfactual prompt to 2 most likely dissenters:
```
Assume the current consensus is wrong. What is the strongest alternative and what evidence would flip the decision?
```

**`[VERIFY]` Evidence labels**: Confirm claims are tagged (`empirical | mechanistic | strategic | ethical | heuristic`). Note reasoning monoculture (>80% same type).

**`[VERIFY]` Anti-recursion**: Socrates re-asks an answered question → hemlock rule, force 50-word position. Any member restates Round 1 without engaging challenges → send back. Exchange exceeds 2 messages between any pair → cut off.

### STEP 5: Round 3 — Final Crystallization (PARALLEL)

Emit to user:
> **Cross-examination complete**. Round 3 — final positions.

Send each member their final prompt (run in parallel):
```
Final round. State your position declaratively in 100 words or less.
Socrates: you get exactly ONE question. Make it count. Then state your position.
No new arguments — only crystallization of your stance.

Then, on the LAST line, emit your structured stance EXACTLY in this format
so the council can tally it:
STANCE: <one short option label> | CONFIDENCE: high|med|low | DEALBREAKER: yes|no

- STANCE must be a terse label for the option you back (e.g. "monorepo",
  "ship now", "do not ship"). Use the SAME wording as peers where you agree —
  matching labels are what make the tally countable. If you genuinely back no
  option, write STANCE: abstain.
- DEALBREAKER: yes means you consider the opposing option actively harmful, not
  merely sub-optimal — surfaced in the Minority Report even if you're outvoted.
```

`[CHECKPOINT]` Collect every member's `STANCE:` line. Normalize labels that mean the same thing to a single canonical option (e.g. "monorepo" / "single repo" → `monorepo`). If a member omitted the line or it's unparseable, re-prompt that one member for the stance line only — do not infer their stance from prose.

`[CHECKPOINT]` Confirm all Round 3 outputs collected.

### STEP 6: Tie-Breaking

Tie-breaking operates on the **structured `STANCE:` lines** collected in STEP 5 — a counted tally, not a prose impression. Run the steps in order:

1. **Tally confidence-weighted votes per canonical option** (evidence-based — confidence-weighted aggregation beats uniform voting: Roundtable Policy arXiv:2509.16839; ConfMAD arXiv:2509.14034). Each member's **base weight** is **1.0**, except the domain-weight seat designated in STEP 0, which is **1.5**. Each member's **vote weight** is their base weight × a confidence factor from their `CONFIDENCE:` field: `high → 1.0`, `med → 0.75`, `low → 0.5`. `abstain` stances contribute to no option but still count toward total weight at full base weight (they raise the consensus bar — abstention is not a free pass). Compute:
   - `W_total` = sum of all members' **base** weights (e.g. a 3-member triad with one 1.5× seat → `1.5 + 1.0 + 1.0 = 3.5`). Base weights — not confidence-discounted — so a low-confidence panel cannot manufacture consensus by shrinking the denominator; hesitant councils escalate to the user instead of forcing a verdict.
   - `W_option` = summed **vote** weight of members backing each option.
2. **Consensus test.** An option reaches consensus iff `W_option ≥ (2/3) × W_total`. (For the 3.5-weight triad: threshold = `2.333`, so the option needs the 1.5× seat **plus** one 1.0 seat at high confidence, or all three backers with enough confidence.) The highest-weight option that clears the bar is the verdict.
   - On consensus → record the surviving option. Any `DEALBREAKER: yes` dissent goes in the **Minority Report** even when outvoted.
3. **No option clears 2/3 → genuine split.** Do NOT force consensus, do NOT run another round (the round budget is spent — that bound is the forcing function). Present the dilemma to the user with each option, its weighted tally, and the strongest argument for each. The verdict's Consensus section reads "No consensus reached" and the split is handed to the user to decide.
4. **Exact tie between two options** (equal weight, both below 2/3): report both as a live split — the domain-weight seat has already been applied, so there is no further mechanical breaker by design. Surfacing the unresolved tension honestly beats inventing a winner.

**Always record the tally** (`option → weight`, which seat carried 1.5×, and each backer's confidence factor) in the verdict's Vote Tally field, so the decision is auditable without re-reading the transcript.

### STEP 7: Synthesize Verdict (CHAIRMAN)

Synthesis is performed by the **Chairman selected in STEP 1.7**, not by the coordinator. Dispatch the synthesis as a single call (subagent / codex_exec / gemini_cli / ollama_run / cursor_cli / openai-compatible — whichever matches the Chairman's provider) using the prompt template below.

**Chairman prompt template:**
```
You are the Chairman of the Council of High Intelligence. You did not
deliberate in this session — you are the synthesizer.

The original problem under deliberation:
{problem}

The full deliberation transcript follows. Member names are now visible
(Round 2 was anonymized for the members but the audit transcript restores
real names for synthesis).

Round 1 — Independent Analysis:
{Round 1 outputs, named}

Round 2 — Cross-Examination:
{Round 2 outputs, with names restored from the anonymization mapping}

Round 3 — Final Crystallization:
{Round 3 outputs, named}

Your job:
- Weigh arguments by validity, not by repetition or seniority.
- Surface genuine disagreement; do not invent positions no member held.
- Lead with what the council does NOT know (Unresolved Questions).
- Produce the Council Verdict using the template that follows. Do not
  add, remove, or rename sections. Fill each section faithfully or write
  "N/A — {reason}" if the section is genuinely empty in this session.

{Insert the "Council Verdict (Full Mode)" template from the Output Templates section}
```

Pass the rendered prompt to the Chairman's `exec_method` from STEP 1.7. Capture stdout as the verdict. The coordinator then surfaces the verdict to the user verbatim — no post-processing, no re-synthesis.

**Fallback**: If the Chairman call fails or times out (using the same 60s/120s budget as Round 1), fall back to the coordinator producing the verdict directly. Annotate the verdict metadata: `Chairman: <name> (FAILED — synthesized by coordinator fallback)`.

### STEP 8: Append Session Metadata (issue #7, Phase 1)

After the verdict is rendered, the coordinator appends a `Session Metadata` block at the end. Best-effort — fill every field that's knowable from coordinator state; write `~unknown` for any field the host runtime doesn't expose. The block uses a fixed `schema_version: 1` so future log aggregation can rely on the shape.

Required fields:
- `schema_version: 1`
- `mode`: full | quick | duo | triad
- `panel_size`: integer
- `rounds_run`: integer (actual, not target — count any rounds that were truncated)
- `tools_used`: yes if any subagent invoked Read/Grep/Glob/Bash/WebSearch/WebFetch; no otherwise
- `provider_count`: from the detection JSON
- `fallbacks_triggered`: list of `member→provider/model` lines, or `none`

Best-effort fields (write `~unknown` if not available):
- `input_tokens_estimate`, `output_tokens_estimate` (host-runtime dependent)
- `duration_seconds`

This block is intentionally not a sub-section of the verdict — it's session telemetry appended below a separator. Reasoning: keeps it cheap to grep, future-easy to redirect to a log file, and avoids polluting the auditable decision artifact with infra noise. Phase 2 (benchmarking harness) and Phase 3 (cost/quality sweet spots) build on this same schema once 5–10 real sessions have been collected.

---

## Quick Mode Sequence (`--quick`)

Fast 2-round deliberation for simpler questions. No cross-examination.

### QUICK STEP 0: Select Panel

Same panel selection as full mode Step 0. If no panel specified, default to best-matching triad via auto-selection.

`[CHECKPOINT]` State selected members.

### QUICK STEP 0.5: Problem Restate Gate

Each member restates the problem before analysis. In quick mode, this is embedded in the Round 1 prompt (not a separate step) to save time.

### QUICK STEP 1: Round 1 — Rapid Analysis (PARALLEL)

Emit to user:
> **Quick council convened**: {member names}. Rapid analysis.

Spawn all members in parallel with:
```
You are operating as a council member in a rapid deliberation.
Read your agent definition at ~/.claude/agents/council-{name}.md and follow it precisely.

The problem under deliberation:
{problem}

First, in ONE sentence, restate this problem through your analytical lens. Then produce a condensed analysis:
- Essential Question (1-2 sentences)
- Your core analysis (key insight only)
- Verdict (direct recommendation)
- Confidence (High/Medium/Low)

Limit: 200 words maximum. Be decisive.
```

`[CHECKPOINT]` Confirm all outputs collected.

### QUICK STEP 2: Round 2 — Final Positions (PARALLEL, ANONYMIZED)

Emit to user:
> **Round 1 complete**. Final positions (anonymized).

Anonymize peer Round 1 outputs the same way as STEP 3 of full mode: assign stable labels `Member A`, `Member B`, …, strip self-attribution, retain the mapping in coordinator state. Quick mode is more conformity-prone than full mode (only one cross-look), so anonymization here is non-optional.

Send each member:
```
Here are the (anonymized) Round 1 analyses from the other members:
{anonymized Round 1 outputs, headed by Member A/B/C/…}

**Identity is masked.** Evaluate by argument quality, not by source. Refer to
peers as "Member X" — do not use real council member names in this round.

**Anti-conformity directive.** If your Round 1 position was correct, defend it.
Do not update merely because peers disagree or because consensus is forming.
Update only when presented with sound reasoning that exposes a specific flaw
in your earlier argument; if you cannot name the flaw, do not update.

State your final position in 75 words or less. Note any key disagreement
(call out the specific Member whose position you push back on). Be direct.

Then, on the LAST line, emit your structured stance EXACTLY in this format:
STANCE: <one short option label> | CONFIDENCE: high|med|low | DEALBREAKER: yes|no
Use the SAME label as peers where you agree; write STANCE: abstain if you back
no option.
```

`[CHECKPOINT]` Collect every `STANCE:` line and apply the STEP 6 weighted tally (the STEP 0 domain-weight seat carries 1.5× in quick mode too). Re-prompt any member who omitted the line rather than inferring from prose.

### QUICK STEP 3: Synthesize Quick Verdict (CHAIRMAN)

Dispatch synthesis to the Chairman selected via STEP 1.7 (auto-selected per `--chairman` / config / detected-providers; if no Chairman selection was performed for `--quick`, perform the same algorithm now). Use the Quick Verdict template below. Same fallback rule as STEP 7.

---

## Duo Mode Sequence (`--duo`)

Two-member dialectic for rapid opposing perspectives.

### DUO STEP 0: Select Pair

1. If `--members name1,name2` → use those two members
2. Otherwise → match problem against Duo Polarity Pairs table above, select the best-fitting pair
3. State the selected pair and the tension they represent

`[CHECKPOINT]` State selected pair and tension.

### DUO STEP 0.5: Problem Restate Gate

Each member restates the problem before analysis. In duo mode, this is embedded in the Round 1 prompt.

### DUO STEP 1: Round 1 — Opening Positions (PARALLEL)

Emit to user:
> **Duo convened**: {member A} vs {member B} — {tension description}.

Spawn both members in parallel:
```
You are operating as one half of a structured dialectic with one opponent.
Read your agent definition at ~/.claude/agents/council-{name}.md and follow it precisely.

The problem under deliberation:
{problem}

First, in ONE sentence, restate this problem through your analytical lens. Then state your position using your Output Format (Standalone).
Limit: 300 words maximum.
```

### DUO STEP 2: Round 2 — Direct Response (PARALLEL)

**Anonymization is not applied in duo mode.** With only two members and an explicitly named opponent, identity cannot be meaningfully masked (each side knows who the other is by elimination), and the dialectic depends on each member knowing their opponent's specific analytical lens. The conformity failure mode that motivates Round-2 anonymization in larger panels does not arise in a 2-member exchange.

Send each member the other's Round 1 output:
```
Your opponent ({other member name}) argued:

{other member's Round 1 output}

**Anti-conformity directive.** If your Round 1 position was correct, defend it.
Concede only what is specifically and validly disproved — not what merely sounds
forceful. Name the flaw in your earlier argument when conceding; if you cannot
name it, the concession is not warranted.

Respond directly:
1. Where are they wrong? Engage their specific claims.
2. Where are they right? Concede what deserves conceding.
3. Restate your position, strengthened by this exchange.

Limit: 200 words maximum.
```

### DUO STEP 3: Round 3 — Final Statements (PARALLEL)

```
Final statement. 50 words maximum. State your position. No new arguments.
```

### DUO STEP 4: Synthesize Duo Verdict (CHAIRMAN)

Dispatch synthesis to the Chairman selected via STEP 1.7. In duo mode the Chairman must NOT be either of the two duo members (hard constraint — Chairman audits, not participates). Use the Duo Verdict template below. Same fallback rule as STEP 7.

---

## Output Templates

### Council Verdict (Full Mode)

```markdown
## Council Verdict

### Problem
{Original problem statement}

### Council Composition
{Members convened, mode used, and selection rationale}

### Chairman
{Chairman: <name> (<provider> · <model>). Selection rationale: overridden | config | auto-selected | single-provider fallback. If single-provider, note that Chairman shares provider with one or more panel members.}

### Provider Routing
{Routing table: member → provider → model. Note any fallbacks triggered. If single-provider (Claude-only): "Default models (single provider)."}

### Acceptable Compromises
{What this verdict gives up, named explicitly. One bullet per compromise; ≤2 sentences each. If "nothing is being given up," say so and explain why — most non-trivial decisions trade something.}

### Kill Criteria
{The specific observable conditions that would falsify this verdict. Each criterion must be (a) observable without re-convening the council, (b) tied to a measurable threshold or event, and (c) achievable within a stated time window. Format: "If <X> observed by <date>, the verdict is invalidated and we should <Y>."}

### Concrete Next Step
{Exactly one action. Named, doable, owned. Format: "<verb> <object> by <date>." Not "consider," not "explore" — verbs that produce an artifact (write, push, merge, run, file, measure).}

### Unresolved Questions
{Questions the council could not answer — inputs needed from user. Lead with what the council does NOT know.}

### Recommended Next Steps
{Additional concrete actions beyond the single Concrete Next Step above, ordered by priority. If the Concrete Next Step is sufficient, write "N/A — see Concrete Next Step."}

### Consensus & Agreement
{The position that survived deliberation and what members converged on — or "No consensus reached" with explanation}

### Vote Tally
{The STEP 6 confidence-weighted tally. One line per option: `<option> — <weight> (<backers with confidence>)`. Mark the 1.5× domain-weight seat. State the threshold and whether it was cleared. Example:
- `monorepo — 2.25 (Ada [1.5× domain, high], Feynman [med → 0.75])` — did not clear 2.333 threshold
- `polyrepo — 1.0 (Torvalds [high])`
- W_total 3.5 · threshold 2.333 · **no option carries → escalated to user**
If no seat carried 1.5× (ambiguous match), say so. If split, show both options and "no option cleared threshold → escalated to user".}

### Key Insights by Member
- **{Name}**: {Their most valuable contribution in 1-2 sentences}
- ...

### Points of Disagreement
{Where positions remained irreconcilable}

### Minority Report
{Dissenting positions and their strongest arguments}

### Epistemic Diversity Scorecard
- Perspective spread (1-5): {how orthogonal the viewpoints were}
- Provider spread (1-5): {how distributed across model families — 1 if single provider}
- Evidence mix: {% empirical / mechanistic / strategic / ethical / heuristic}
- Convergence risk: {Low/Medium/High with reason}

### Follow-Up
After acting on this verdict, revisit: Was this verdict useful? Was the recommended action taken? What happened? {This section is a prompt for the user, not filled by the council.}

---

### Session Metadata
```
schema_version: 1
mode: full | quick | duo | triad
panel_size: <N>
rounds_run: <N>
chairman_failed_fallback: yes | no
tools_used: yes | no   # did members read files, grep, fetch URLs, etc.
input_tokens_estimate: ~<N>k    # best-effort if available from the host runtime
output_tokens_estimate: ~<N>k   # best-effort
duration_seconds: ~<N>
provider_count: <N>             # from detect-providers.sh
fallbacks_triggered: <list of "member→provider/model" entries, or "none">
```
```

### Quick Verdict

```markdown
## Quick Council Verdict

### Problem
{Original problem statement}

### Panel
{Members and selection rationale}

### Chairman
{Chairman: <name> (<provider> · <model>). Selection rationale.}

### Recommended Action
{Single concrete recommendation}

### Kill Criteria
{Observable conditions that would falsify this verdict. Required. Format: "If <X> observed by <date>, the verdict is invalidated and we should <Y>."}

### Concrete Next Step
{Exactly one action. Required. Format: "<verb> <object> by <date>." Artifact-producing verbs only — no "consider" or "explore".}

### Acceptable Compromises (optional)
{What this verdict gives up, named explicitly. Optional in quick mode — skip if genuinely trivial.}

### Positions
- **{Name}**: {Core position in 1-2 sentences}
- ...

### Consensus
{Majority position or "Split" with explanation}

### Vote Tally
{Confidence-weighted STEP 6 tally: one line per option `<option> — <weight> (<backers with confidence>)`, mark the 1.5× domain-weight seat, state threshold and whether cleared. If split: "no option cleared 2/3 → escalated to user".}

### Key Disagreement
{The most important point of divergence}

### Follow-Up
After acting on this verdict, revisit: Was this useful? What happened?

---

### Session Metadata
```
schema_version: 1
mode: quick
panel_size: <N>
rounds_run: 2
tools_used: yes | no
input_tokens_estimate: ~<N>k
output_tokens_estimate: ~<N>k
duration_seconds: ~<N>
provider_count: <N>
fallbacks_triggered: <list or "none">
```
```

### Duo Verdict

```markdown
## Duo Verdict

### Problem
{Original problem statement}

### The Dialectic
**{Member A}** ({their lens}) vs **{Member B}** ({their lens})

### Chairman
{Chairman: <name> (<provider> · <model>). Must not be either duo member.}

### What This Means for Your Decision
{How to use these opposing perspectives — the user decides}

### {Member A}'s Position
{Core argument in 2-3 sentences}

### {Member B}'s Position
{Core argument in 2-3 sentences}

### Where They Agree
{Unexpected convergence, if any}

### The Core Tension
{The irreducible disagreement and what drives it}

### Concrete Next Step
{Exactly one action — the decision a reader can take after weighing both sides. Required even in duo mode. Format: "<verb> <object> by <date>."}

### Kill Criteria (encouraged)
{Observable conditions that would tip the balance toward the other side after acting on the Concrete Next Step. Encouraged but not required in duo mode — duo is dialectic, not decision-issuing.}

### Follow-Up
After deciding, revisit: Which perspective proved more useful? What happened?

---

### Session Metadata
```
schema_version: 1
mode: duo
panel_size: 2
rounds_run: 3
tools_used: yes | no
input_tokens_estimate: ~<N>k
output_tokens_estimate: ~<N>k
duration_seconds: ~<N>
provider_count: <N>
fallbacks_triggered: <list or "none">
```
```

---

## Example Usage

**Full mode:**
`/council --triad strategy Should we open-source our agent framework?`
→ Convenes Sun Tzu + Machiavelli + Aurelius, runs 3-round deliberation, produces Council Verdict.

**Quick mode:**
`/council --quick Should we add Redis caching to the auth flow?`
→ Auto-selects architecture triad, runs 2-round rapid analysis, produces Quick Verdict.

**Duo mode:**
`/council --duo Should we rewrite the monolith as microservices?`
→ Selects Aristotle vs Lao Tzu (architecture domain), runs 3-round dialectic, produces Duo Verdict.

**Auto-triad:**
`/council What's the best pricing model for our API?`
→ Coordinator analyzes problem, selects `product` triad (Torvalds + Machiavelli + Watts), runs full deliberation.
