# Claude Skills for Customer Marketing and Advocacy

Three Claude skills I built for the work I do every day: running advocate programs, writing customer stories, and proving what those programs are worth.

A skill is a set of instructions Claude loads when a request matches it. Think of it as a playbook you hand to a sharp new teammate: they follow your process every time, without you re-explaining it.

| Skill | Use it to | Example request |
|---|---|---|
| [advocate-nurture-program](skills/advocate-nurture-program/SKILL.md) | Design or review a 90-day advocate nurture program that scales, with consent built in | "Build a nurture plan for our 300 new advocates" |
| [customer-story-drafter](skills/customer-story-drafter/SKILL.md) | Turn an interview transcript into a first-draft case study with exact quotes and a list of claims to confirm | "Draft a customer story from this transcript" |
| [program-measurement](skills/program-measurement/SKILL.md) | Build a measurement plan or impact report that goes from activity counts to revenue impact | "How should we measure our reference program?" |

## How they fit together

```mermaid
flowchart LR
    A[advocate-nurture-program<br/>recruit and grow advocates] --> B[customer-story-drafter<br/>turn advocates into proof]
    B --> C[program-measurement<br/>show what it's worth]
    C -. tells you where to invest next .-> A
```

## The ideas behind them

- **Small asks before big asks.** A review comes before a case study, and a case study comes before a keynote.
- **Two tracks, so it scales.** Every advocate gets a thoughtful automated path. Personal attention is unlocked by what advocates do, not by the calendar.
- **Consent decides every ask.** Advocates choose how their name can be used, and every touch respects it.
- **The customer's words carry the story.** Quotes stay exact, and every number gets confirmed.
- **Honest measurement.** Revenue impact is reported as correlation, with sample sizes, including the results that go the wrong way.

## How to install

1. Download a skill's folder (for example `skills/customer-story-drafter`) and zip it.
2. In Claude, go to **Settings → Capabilities → Skills** and upload the zip.
3. Ask for what you need. Claude uses the skill when your request matches its description, or you can name it directly.

## Related repos

- **customer-advocacy-ai-toolkit**: prompts for the everyday jobs of an advocacy team
- **customer-marketing-measurement**: a working report generator that pairs with the measurement skill
- **reference-matcher** and **advocate-readiness-score**: the matching and scoring logic behind a reference program
- **customer-story-playbook**: the full story process, from brief to approvals
- **ai-slop-checker**: catches the habits that make customer stories sound machine-written

## About me

I'm Kathleen Connelly, a customer marketing and advocacy manager with 6+ years in B2B SaaS. I built a customer reference program that reached 170+ referenceable customers in its first 90 days and grew to 400+ advocates.

[LinkedIn](https://www.linkedin.com/in/kathleen-connelly)

## License

MIT
