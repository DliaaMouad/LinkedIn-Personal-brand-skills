# LinkedIn Personal Brand Skill

This is a Claude Code skill that takes someone from zero followers to paying clients on LinkedIn. It covers positioning, profile, content, hooks, engagement, lead magnets, offers and pricing, DM sales, and a growth roadmap. It works for any niche and any business model: service, coaching, product, SaaS, or a job seeker turning freelancer.

The methods come from 51 videos by **Lara Acosta, Matt Gray, Chris Donnelly, Josh Sanders and Jasmin Alić**. Each method is credited to its creator. Where creators disagree, both views are kept. Figures are the creators' own claims. Anything that breaks LinkedIn's User Agreement (pods, bots, automation, scraping, account sharing) is left out.

## Install

Personal (available in every project):
```bash
mkdir -p ~/.claude/skills && cp -r linkedin-personal-brand ~/.claude/skills/
```

Or for one project only:
```bash
mkdir -p .claude/skills && cp -r linkedin-personal-brand .claude/skills/
```

Then ask Claude something like "Help me build my LinkedIn personal brand" or "Rewrite my LinkedIn profile."

## What it does
1. It interviews you one question at a time: niche, experience, goals, followers, offer, hours per week.
2. It diagnoses which of the 10 stages you're in and starts there.
3. It writes real outputs from your own material: profile copy, a 30-day calendar, posts, hooks, a lead magnet, DM scripts and an offer ladder. It never invents proof.
4. It ends each session with a 7-day action list.

## Structure
```
linkedin-personal-brand/
├── SKILL.md            workflow and rules
├── references/         one file per stage, plus disagreements.md and sources.md
└── templates/          profile, post, carousel, lead magnet, DM scripts, 30-day calendar
```

This skill is not affiliated with LinkedIn or with any of the creators.
