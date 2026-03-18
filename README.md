# Personal Board of Advisors

A Claude Code skill that gives you a personal board of expert advisors. Present any question or decision, and a diverse panel debates it Socratic-style — challenging assumptions, surfacing blind spots, and delivering concrete recommendations.

Inspired by MBA case discussions: a moderator (the professor) drives the conversation, drawing out perspectives from advisors with different backgrounds, challenging easy consensus, and pushing for specificity.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- A Claude API key or Claude Pro/Max subscription

That's it. No other dependencies, no build step, no server.

## Setup (2 minutes)

### Option A: Use from any directory (recommended)

1. Clone this repo anywhere on your machine:
   ```bash
   git clone https://github.com/vmuttineni-1/board-of-advisors.git ~/board-of-advisors
   ```

2. Create a global skill wrapper that points to it. Create the file `~/.claude/skills/board/SKILL.md`:
   ```bash
   mkdir -p ~/.claude/skills/board
   ```

   Then create `~/.claude/skills/board/SKILL.md` with this content (replace `YOUR_PATH` with the actual path where you cloned the repo):

   ```markdown
   ---
   name: board
   description: "Convene your Personal Board of Advisors."
   user_invocable: true
   ---

   # Board of Advisors (Global Wrapper)

   ## CRITICAL: Progressive Output
   **Output visible text to the user at every step.** Do NOT silently read all files before producing output.

   ## Setup
   1. Read the moderator definition from `YOUR_PATH/board-of-advisors/moderator/moderator.md`
   2. Read ALL advisor persona files (`.md` files directly in `YOUR_PATH/board-of-advisors/advisors/`, NOT `knowledge/` or `README.md`)
   3. **Immediately output the case framing and advisor selection** before reading knowledge files
   4. Read knowledge files from `YOUR_PATH/board-of-advisors/advisors/knowledge/{advisor-name}.md` only for selected advisors
   5. Session transcripts are saved to and loaded from `YOUR_PATH/board-of-advisors/sessions/`
   6. Follow the full skill instructions from `YOUR_PATH/board-of-advisors/.claude/skills/board/SKILL.md`, outputting each section progressively
   ```

3. Restart Claude Code. The `/board` command is now available from any directory.

### Option B: Use from within the repo directory

1. Clone this repo:
   ```bash
   git clone https://github.com/vmuttineni-1/board-of-advisors.git
   cd board-of-advisors
   ```

2. Start Claude Code from inside this directory:
   ```bash
   claude
   ```

3. The `/board` command is automatically available — no extra setup needed.

## Usage

```
/board Should I pivot from a B2B SaaS model to a marketplace model?
```

```
/board We're considering raising a Series A but our unit economics are marginal. What should we do?
```

```
/board How should we structure our product team as we scale from 10 to 50 engineers?
```

The board will:
1. Frame your question as a structured case
2. Select the most relevant advisors (3-5 out of 8)
3. Run Round 1: each advisor gives their perspective
4. Reality Check: verify key claims via web search
5. Run Round 2: targeted debate where advisors challenge each other
6. Deliver a final synthesis with recommendations, next steps, and open questions
7. Save a transcript so you can continue the discussion later

### Follow-up Questions

**Same session:** Just type your follow-up naturally — the board remembers everything.

**New session:** Run `/board` again. If there's a recent transcript, it will offer to continue where you left off.

## How It Works

```
You present a question
        |
Moderator frames the case
and selects 3-5 advisors
        |
Round 1: Each advisor gives
their perspective
        |
Reality Check: Key claims
verified via web search
        |
Moderator identifies tensions,
gaps, and hidden assumptions
        |
Round 2: Advisors challenge
each other, moderator probes
        |
Final Synthesis:
 - Board's assessment
 - Key recommendations
 - Prioritized next steps
 - Hidden assumptions uncovered
 - Points of disagreement
 - Questions to go deeper
        |
Transcript saved for
future follow-ups
```

## The Board (8 advisors)

| Advisor | Core Lens | Clashes With |
|---------|-----------|-------------|
| **Growth & Retention Strategist** | Distribution beats product. Retention is gold. | Finance (spend vs. efficiency) |
| **Strategic Product Leader** | Strategy problems masquerade as execution problems. | Startup Founder (deliberation vs. speed) |
| **Startup Founder & Fundraising Advisor** | Speed and conviction under uncertainty. | Customer Discovery (ship vs. research) |
| **Finance & Monetization Strategist** | Unit economics don't lie. Capital efficiency wins. | Growth (caution vs. aggression) |
| **Leadership & Organizational Coach** | Organizations are human systems. Culture eats strategy. | AI Strategist (people vs. technology) |
| **AI & Technology Strategist** | AI is reshaping everything. Demand rigor, not demos. | Leadership Coach (tech vs. humans) |
| **Customer Discovery & Design Expert** | Talk to customers. Solutions without discovery are guesses. | Startup Founder (research vs. speed) |
| **Go-to-Market & Positioning Strategist** | Positioning determines everything downstream. | Product Leader (messaging vs. product) |

## Customize Your Board

- **Add an advisor:** Copy `templates/advisor-template.md` to `advisors/your-advisor.md`, create a matching `advisors/knowledge/your-advisor.md`
- **Modify the moderator:** Edit `moderator/moderator.md`
- **Remove an advisor:** Delete their files from `advisors/` and `advisors/knowledge/`

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide and quality checklist.

## Project Structure

```
board-of-advisors/
├── .claude/skills/board/
│   └── SKILL.md             # Skill definition (the orchestration logic)
├── advisors/                 # Advisor persona files
│   ├── knowledge/            # Deep knowledge bases per advisor
│   └── README.md             # Advisor schema documentation
├── moderator/
│   └── moderator.md          # Moderator (professor) definition
├── sessions/                 # Saved discussion transcripts (gitignored)
├── templates/
│   └── advisor-template.md   # Blank template for new advisors
├── examples/                 # Sample board outputs
├── CONTRIBUTING.md           # How to add advisors
└── README.md
```

## What is a Claude Code Skill?

A skill is a reusable prompt that Claude Code can execute. Skills live in `.claude/skills/` directories as markdown files. When you type `/board`, Claude Code reads the skill's instructions and follows them — reading advisor files, running the debate, and producing output. No code, no server, no API — just structured markdown that tells Claude what to do.

Learn more: [Claude Code Skills Documentation](https://docs.anthropic.com/en/docs/claude-code/skills)

## License

MIT
