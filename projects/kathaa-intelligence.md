# Kathaa Intelligence

Status: in design and early build. Evenings and weekends.

[Kathaa](https://kathalife.in) is my wife's brand of contemporary Banarasi sarees, made in Banaras for everyday wear, each with a story imagined with AI. She runs the business. I'm building the system it runs on: Kathaa Intelligence.

The aim is to help bring younger Indian women back to the saree, a garment that is losing ground as everyday wear (see the [saree research](saree-decline-research.md)). A small brand can't outspend anyone, so it has to learn faster. Kathaa Intelligence is meant to observe, decide, create, act, measure and learn in one loop, with the owner approving every material decision.

## The four parts

| Part | What it does |
|---|---|
| KAME (Kathaa Automated Marketing and Intelligence Engine) | The thinking layer. Research, first-party data from the website and social pages, audience and influencer intelligence, strategy, experiments and learning. |
| Communication 360 | Turns approved strategy into communication: scripts, characters, locations, product shots, reels, captions and campaigns. |
| Hermes | The execution layer. An AI agent that runs approved tasks and reports back what happened. It runs locally in a Docker container, so it can only touch the folders and tools it is given. |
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

## Design rules I set

- Nothing material is assumed. Every statement is tagged as a fact, owner decision, assumption, inference, hypothesis or unknown.
- No unexplained scores. Every formula, weight and threshold is written down with its reasoning and version.
- Approved things are locked and versioned, never edited in place. A reel records exactly which script, character, location and product version it used.
- Failed experiments stay on record so the system doesn't repeat them.
- Claude and ChatGPT help design and build it, but they are not the production brain. Rules, data, approvals and learning stay under Kathaa's control.

## Example: the reel pipeline

The first reel is the pilot for a standard production process: research, hook, script lock, character and location locks, product lock, continuity, shot plan, AI video generation in 9:16, shot-by-shot checks, audio, captions, final QA and owner approval. One principle from the pilot: one tool builds a correct frame, another makes it move, and only failed shots are regenerated.

## Built with

Claude and ChatGPT for design and implementation, Hermes Agent in Docker on WSL, Freepik and Google Flow for images and video, ElevenLabs for voice, Apify for data collection.
