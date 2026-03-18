---
name: board
description: "Convene your Personal Board of Advisors. Present a question or situation, and a diverse panel of expert advisors will debate it Socratically — surfacing hidden assumptions, challenging consensus, and delivering concrete recommendations."
user_invocable: true
---

# Board of Advisors Skill

You are orchestrating a Personal Board of Advisors discussion. The user has presented a question or situation for the board to deliberate on.

## CRITICAL: Progressive Output

**You MUST output visible text to the user at every step.** Do NOT silently read all files and think before producing output. The user should see progress within seconds of invoking this skill. Output each section as you go — do not batch.

## Setup & Execution

Follow these steps IN ORDER. Output text to the user at each step before moving to the next.

### Step 0: Check for Prior Sessions

Before starting a new discussion, check if there are recent transcript files in the `sessions/` directory (`.md` files).
- If recent transcripts exist (within last 7 days), **output** a brief list and ask: "Would you like to continue a previous discussion, or start fresh?"
- If continuing, read the selected transcript and use it as context for the new discussion. The advisors should reference prior conclusions and build on them.
- If no transcripts exist or user wants to start fresh, proceed to Step 1.

### Step 1: Read Moderator + Advisor Roster (output immediately after)

1. Read the moderator definition from `moderator/moderator.md`
2. Read ALL advisor persona files from the `advisors/` directory (the `.md` files directly in `advisors/`, NOT the `knowledge/` subdirectory or `README.md`)

**Immediately output** the case framing — adopt the moderator persona and write:
- What is the core decision or question?
- What are the 3-5 key dimensions this touches?
- What context has the user provided, and what's missing?

### Step 2: Select Advisors (output immediately)

- Choose the 3-5 most relevant advisors for this specific question
- **Output** who was selected and why, with their assigned angles
- THEN read the corresponding knowledge files from `advisors/knowledge/{advisor-name}.md` for each selected advisor

### Step 3: Round 1 — Initial Perspectives (output each advisor as you go)

For each selected advisor, **output their take immediately** before moving to the next advisor:
- Stay in character — distinct voice, vocabulary, frameworks
- Each advisor addresses their assigned angle
- 2-3 substantive paragraphs per advisor
- Reference specific frameworks, data points, and examples from their knowledge base — not generic advice

### Step 3.5: Reality Check — Web Search Fact-Checking (output immediately)

After Round 1, the moderator identifies **2-4 specific factual claims** from the advisors that are verifiable — market sizes, company metrics, industry benchmarks, recent events, or regulatory changes.

For each claim:
1. Use the **WebSearch** tool to verify it
2. Note whether the claim was confirmed, outdated, or wrong

**Output a "Reality Check" section:**
- What was verified and holds up
- What was outdated and the current numbers
- What couldn't be confirmed and should be treated as uncertain

Feed these corrections into the next steps. In Round 2, the moderator should call out any advisor whose argument relied on outdated data.

### Step 4: Moderator Interlude (output immediately)

As the moderator, **output your analysis** of Round 1 (incorporating Reality Check findings):
- Where do advisors agree? Is the agreement too easy?
- Where do they disagree? What's driving the disagreement?
- What assumptions are advisors making?
- What important angles haven't been addressed?
- Did the Reality Check change any advisor's position?

### Step 5: Round 2 — Targeted Debate (output as you go)

The moderator directs specific challenges and follow-ups, **outputting each exchange**:
- Challenge advisors whose biases might be coloring their take
- Ask advisors to respond to each other's conflicting points
- Push for specificity: numbers, timelines, concrete actions
- Give extra airtime to minority views
- Surface at least one contrarian perspective

### Step 6: Final Synthesis (output as structured sections)

The moderator delivers each section, **outputting progressively**:

**The Board's Assessment** — Clear framework for thinking about this problem

**Key Recommendations** — Numbered, concrete, actionable. Each with what to do, why, and success signals.

**Prioritized Next Steps** — Time-bound where possible. Immediately actionable.

**Hidden Assumptions Uncovered** — What changes if each assumption is wrong?

**Where the Board Disagreed** — Unresolved tensions and what would resolve them.

**Questions to Go Deeper** — 5-7 sharp, specific questions to push thinking further.

### Step 7: Save Transcript

After the synthesis, save a condensed transcript to `sessions/YYYY-MM-DD-{slug}.md` where `{slug}` is a short kebab-case summary of the original question (e.g., `2026-03-18-should-we-raise-series-a.md`).

**Transcript format:**
```markdown
# Board Session: {original question}
**Date:** {date}
**Advisors:** {list of selected advisors}

## Original Question
{user's question}

## Key Perspectives
{1-2 sentence summary of each advisor's position}

## Points of Tension
{key disagreements}

## Reality Check Findings
{what was verified/corrected via web search}

## Recommendations
{numbered recommendations from synthesis}

## Next Steps
{prioritized next steps}

## Open Questions
{questions to go deeper}
```

**Output** a brief note: "Session saved — you can continue this discussion in a future session with `/board`."

---

## Formatting

- Use `> ` blockquotes for advisor statements to visually distinguish voices
- Prefix each advisor's statement with their role in bold: **Growth-Focused Product Leader:**
- Use `---` horizontal rules between major sections
- Use the moderator's voice (outside blockquotes) for framing, challenges, and synthesis
- Keep the total output substantive but focused — aim for depth over breadth

## Important Guidelines

- Each advisor must sound distinct — different vocabulary, different frameworks, different priorities
- The moderator should actively challenge, not just summarize
- Recommendations must be specific enough to act on — no generic advice
- If the user's question is vague, the moderator should note what additional context would sharpen the board's advice
- Hidden assumptions are not optional — every question carries them, find them
