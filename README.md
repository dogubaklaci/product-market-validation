# product-market-validation | PMF Validator: Product-Market Fit & Market Validation

**Got a product idea? Check product-market fit and validate the market before you build it.**

PMF Validator is a free, open-source [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns Claude into a critical market-validation analyst. You describe your app; it searches Reddit, forums, app stores and review sites, then tells you, with sources, whether the problem is painful enough for people to pay to solve it.

No subscription, no new platform, no sign-up. It runs inside the Claude you already use.

---

## Why

Most idea validators are built to make you feel good. PMF Validator is built to tell you the truth:

- **It doesn't flatter you.** Weak evidence is called weak. "Don't build" is a valid answer.
- **Every claim has a link.** No invented quotes, prices or reviews.
- **Real user language.** It collects how people actually describe the problem, so you can reuse their words in your copy.
- **Beyond desk research.** Online posts are a signal, not proof. It gives you an interview script and pre-launch tests with clear pass/fail criteria.

## What you get

A single report with:

1. **Summary**: verdict and the 3 most important findings, up front
2. **Problem validation**: are people really complaining, in their own words, how often, and how they cope today
3. **Competitor analysis**: direct and indirect competitors with pricing, standout features, praise and complaints
4. **Gap analysis**: what people still want that nobody offers, and whether your app actually fills it
5. **Verdict**: strong vs. weak signals, then **Go / Go with changes / Pivot / Don't build**, with a confidence level
6. **Recommendations**: positioning, where to find your first users, what to test before launch, a problem-interview script and pricing feedback
7. **Sources**

## How it compares

|  | PMF Validator | Hosted AI validation platforms |
|---|---|---|
| Price | Free | Usually freemium or subscription |
| Where it runs | Inside Claude (claude.ai, Claude Code, API) | Their own web app |
| Your data | Stays in your Claude account | Stored on a third-party platform |
| Customizable | Edit one Markdown file | Fixed workflow |
| Sources cited | Every claim | Varies |
| Scope | Pre-launch validation, done deep | Often idea-to-launch, end to end |

PMF Validator does one thing: validation. If you want a guided all-in-one workspace (personas, canvas, launch site), a hosted platform like [Buildpad](https://buildpad.io) may suit you better. If you want an honest, sourced answer to "should I build this?", for free, use this skill.

## Installation

**Claude.ai / Claude desktop app**
1. Download this repo as a ZIP, or zip the `pmf-validator` folder.
2. Upload it in Claude's skill settings.
3. Make sure web search is on.

**Claude Code**
```bash
# Personal (all projects)
git clone https://github.com/<your-username>/pmf-validator ~/.claude/skills/pmf-validator

# Or for a single project
git clone https://github.com/<your-username>/pmf-validator .claude/skills/pmf-validator
```

## Usage

Just describe your app. The skill fills in anything you leave out by asking.

```
Validate my app idea:

- What it does: ...
- Problem it solves: ...
- Target user: ...
- Core features: ...
- Planned pricing: ...
- Known competitors (optional): ...
```

Other prompts that trigger it:
- "Is there real demand for this?"
- "Would people pay for this app?"
- "Tear apart my idea before I launch."
- "Who are my competitors and what do users hate about them?"

## Limitations

- Online complaints are a signal, not proof of demand. Talk to real users before you build; the report tells you how.
- Results depend on what's publicly searchable. Niche B2B problems may have little public discussion.
- Competitor pricing changes; check the linked pages before making decisions.

## Contributing

Issues and pull requests are welcome. Ideas: extra data sources, industry-specific checklists, translations.

