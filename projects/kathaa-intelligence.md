# Kathaa Intelligence

Status: in design and early build. Evenings and weekends.

[Kathaa](https://kathalife.in) is my wife's brand of contemporary Banarasi sarees, made in Banaras for everyday wear, each with a story imagined with AI. She runs the business. I'm building the system it runs on: Kathaa Intelligence.

The aim is to help bring younger Indian women back to the saree, a garment that is losing ground as everyday wear (see the [saree research](saree-decline-research.md)). A small brand can't outspend anyone, so it has to learn faster. Kathaa Intelligence is meant to observe, decide, create, act, measure and learn in one loop, with the owner approving every material decision.

## The four parts

| Part | What it does |
|---|---|
| KAME (Kathaa Automated Marketing and Intelligence Engine) | The thinking layer. Research, first-party data from the website and social pages, audience and influencer intelligence, strategy, experiments and learning. |
| Communication 360 | Turns approved strategy into communication: scripts, characters, locations, product shots, reels, captions and campaigns. |
| Hermes | The execution layer. An AI agent that runs approved tasks and reports back what happened, with access limited to what it needs. |
| Control Tower | Governance across all three: owner approvals, decisions, dependencies, risks, version history and alerts. |

## How they connect

```
            Control Tower (approvals, decisions, history)
                 |             |             |
  KAME  ---->  Communication 360  ---->  Hermes
 (decide)        (create)              (execute)
    ^                                      |
    |______ results and telemetry _________|
```

1. KAME reads the market and Kathaa's own data and proposes a strategy or an experiment.
2. The owner approves it in the Control Tower.
3. Communication 360 turns it into content, built only from locked, approved references.
4. Hermes publishes or runs it and records what happened.
5. Results flow back into KAME, which records the learning and proposes the next step.

## Principles

- The system separates what it knows from what it is guessing, and says which is which.
- Every score has a reason a person can read and question.
- Approved work is locked and versioned, so we can always trace what went out and why.
- Failed experiments are remembered so the system doesn't repeat them.
- AI tools help design and build it, but rules, data, approvals and learning stay under Kathaa's control.

## Example: the first reel

The first reel is the pilot for how every reel will be made. The important things (the story, the woman in it, the place and the saree) are fixed before any video is generated, and each shot is checked against them. Different AI tools are good at different stages, and only the shots that fail are redone.
