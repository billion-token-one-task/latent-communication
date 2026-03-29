# Open Call: Latent Communication Research

[中文版](README.md)

> This repository is an open call for collaborators.
> We are not looking for executors. We are looking for people who want to help push a frontier problem forward.

---

## Why This Is Worth Joining

Latent communication is not just “compressing text more efficiently.”

It points to a new paradigm for multi-agent systems: models communicating through high-dimensional continuous representations rather than natural language as the sole interface. If this works, it changes bandwidth, reasoning structure, multimodal coordination, and even the boundaries of AI auditability.

This field is very new, and the window is short. There are only a handful of public core works so far, and we already have a meaningful starting point: **on GSM8K, we matched full-KV communication accuracy (91%) using only a 512-byte compressed latent message instead of MB-scale token exchange**.

Joining now does not mean catching up on old work. It means helping define the field.

## Why We Opened This Repository

We want to recruit collaborators who are genuinely excited about this direction:

- researchers interested in frontier multi-agent / LLM systems
- people interested in latent communication, state compression, interpretability, or tool use
- collaborators who want to help push real experiments, papers, and open research assets forward

This repository is an **open recruitment entry point**.

`LATENT_COMMUNICATION_RESEARCH.md` is the current background memo for the direction. It explains where we are, what we have already validated, and what important open problems remain.

It is a **reference background file**, not the only fixed route. Concrete collaboration directions will be shaped later based on contributor background and project progress.

---

## Current Open Directions

We are especially interested in collaborators around three directions:

1. **Large-scale compressor training**
   Extend the current compression results from small-scale validation to broader task families and more stable generalization.
2. **Native latent communication pretraining**
   Instead of attaching a compressor head onto frozen models, make latent communication part of pretraining itself.
3. **Latent + tool use hybrid communication**
   Bring latent communication into real-world agent settings: use tokens when exact tool calls matter, and latent channels when high-bandwidth reasoning matters.

---

## How to Apply

If you are interested, please open an Issue in this repository.

**Issue title format:**
`Join Request | Name / Affiliation | Interest Area`

**Please briefly answer these 5 questions in the Issue:**
1. Who are you, and what is your current background / affiliation?
2. Why are you interested in this direction?
3. Which direction would you most like to work on, or what angle do you want to explore?
4. What relevant work have you done before?
5. Roughly how much time can you commit in the next 4-8 weeks, and do you need project resources?

We will start with a lightweight conversation. If there is a good fit, we can move toward a more concrete sub-project and formal research proposal.

---

## After Initial Alignment

If a clear sub-project emerges, formal scoping can later use the organization-level proposal templates:

- [Joule Proposal Template (中文)](https://github.com/billion-token-one-task/.github/blob/main/PROPOSAL_TEMPLATE.md)
- [Joule Proposal Template (English)](https://github.com/billion-token-one-task/.github/blob/main/PROPOSAL_TEMPLATE_EN.md)

---

## Background Memo

- [LATENT_COMMUNICATION_RESEARCH.md](LATENT_COMMUNICATION_RESEARCH.md)

If you read it and feel “this is worth doing, and I want to take ownership of a piece of it,” then this repository is for you.
