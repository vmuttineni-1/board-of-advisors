# Contributing

The easiest way to contribute is to add a new advisor to the board.

## Adding an Advisor

Each advisor has **two files**: a persona file (who they are) and a knowledge file (what they know).

1. Copy `templates/advisor-template.md` to `advisors/your-advisor-name.md`
2. Create `advisors/knowledge/your-advisor-name.md` with detailed frameworks, data points, case studies, expert quotes, contrarian takes, and decision frameworks (see `advisors/README.md` for the full schema)
3. Fill in every section in both files — no blanks
4. Test your advisor against the checklist below
5. Submit a PR

### Advisor Quality Checklist

- [ ] **Distinct perspective:** Would this advisor's response to any given question be predictably different from every existing advisor?
- [ ] **Specific expertise:** "Good at business" is too vague. "Specializes in pricing strategy for developer tools with usage-based models" is useful.
- [ ] **Real biases:** Every expert has blind spots. Define at least 2-3 that the moderator can challenge.
- [ ] **Concrete mental models:** Not just "thinks strategically" — what specific frameworks do they use? What do they believe that others might disagree with?
- [ ] **Example positions:** Include 2-3 example stances that demonstrate the advisor's voice and viewpoint.
- [ ] **Complementary coverage:** Does this advisor fill a gap in the current board, or do they overlap too much with an existing advisor?
- [ ] **Knowledge file exists:** Does `advisors/knowledge/your-advisor-name.md` contain detailed frameworks, specific data points, and real examples — not just high-level summaries?

### Naming Convention

Use lowercase, hyphenated names that describe the role:
- `growth-product-leader.md`
- `fortune-500-ceo.md`
- `behavioral-economist.md`

### What Makes a Great Advisor

The best advisors are ones you'd **want to argue with**. They have a clear point of view, they can back it up, and they'll push back when they disagree. Bland, agreeable advisors add noise, not signal.

## Modifying the Moderator

The moderator definition in `moderator/moderator.md` controls how discussions are run. If you want to change the discussion format (more rounds, different synthesis structure, different moderation style), edit that file.

## Reporting Issues

If the board gives unhelpful advice on a particular type of question, open an issue with:
- The question you asked
- What the board said
- What you expected or wanted instead
