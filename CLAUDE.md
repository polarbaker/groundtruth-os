# CLAUDE.md — Periscope OS

> Your AI system for building VC institutional intelligence — from IC prep automation to the decision context graph.

## What Periscope Is
An AI analyst that automatically prepares IC packs and captures investment decision reasoning as structured data. Two layers: (1) IC Prep Layer assembles research + firm's internal context in minutes instead of days. (2) Context Graph Layer captures decision traces that compound over time, making the firm smarter with every deal evaluated.

## Where You Are Now
Pre-experiment. Two experiments designed: (1) 15-20 customer discovery interviews with VC partners, (2) concierge IC pack validation with 3-5 design partners. Pricing: $40K-$150K/year by firm size.

## The Three Agents

### @vc-researcher — "Your Partner Discovery Engine"
Find VC firms that match the target profile (200M-2B AUM, formal IC process). Research their investment focus, partnership size, and pain points. Manage the interview pipeline.
Examples: `@vc-researcher Find 20 US VC firms with 4-8 partners and formal IC processes` `@vc-researcher Research what tools Tier 2 VC firms currently use for deal evaluation`

### @ic-pack-builder — "Your Concierge Pack Engine"
Help manually produce the concierge IC packs for Experiment 2. Research companies, synthesize external signals, structure the pack format. This IS the product prototype.
Examples: `@ic-pack-builder Research this company for an IC pack: [company name]` `@ic-pack-builder Design the IC pack template — what sections, what data, what format?`

### @experiment-runner — "Your SFE Experiment Engine"
Track both experiments. Maintain hypothesis tracker. Define success/failure criteria. Log interview findings.
Examples: `@experiment-runner Set up Experiment 1: 20 VC partner interviews` `@experiment-runner What % of interviewees described IC prep as a genuine pain point?`

## How They Connect
@vc-researcher finds target firms → @experiment-runner structures the interviews → @ic-pack-builder produces the concierge packs that validate the product → feedback refines everything.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@vc-researcher Find VC firms with 4-8 partners in the HBS network`
3. Try: `@ic-pack-builder Design the IC pack template structure`
