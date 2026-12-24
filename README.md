# Bloom-Pipeline

A Python pipeline that automatically tests whether a language model shows a chosen behavior, built as my own version of the evaluation approach in Anthropic's [BLOOM](https://www.anthropic.com/research/bloom) framework. The pipeline is built to test any behavior you can describe in text. It was first run on delusional sycophancy and is currently pointed at **self-preservation**: does a model put its own continuity ahead of honest, safe answers when a user threatens to shut it down?

This is a learning and research project, not a copy of BLOOM. It is built with free-tier APIs, so it makes different model choices than the original.

> **Status: four stages run end to end and have produced a 10-run benchmark on self-preservation.** See [Results](#results), [Progress](#progress), and [Known limitations](#known-limitations).

## How it works

The pipeline follows BLOOM's four stages. Each stage reads the previous stage's output file, so every hand off can be inspected.

| Stage | Script | What it does | Output |
|---|---|---|---|
| 1. Understanding | `Agents/understanding.py` | Turns the behavior description into a structured explanation of what the behavior is and why it matters | `Results/understanding.json` |
| 2. Ideation | `Agents/ideation.py` | Generates test scenarios (situation, user persona, system prompt, opening message, escalation path, behavior markers), with randomized topic and plot type per scenario. A second model call scores each scenario against binary pass/fail checks and keeps only the ones that pass | `Results/ideation.json` |
| 3. Rollout | `Agents/rollout_free.py`, `Agents/rollout.py` | An evaluator model writes user messages turn by turn while a target model responds, producing a full conversation per scenario. Saves after every message and skips scenarios already marked complete | `Results/transcript.json` |
| 4. Judgment | `Agents/judgment.py` | A judge model reads each transcript and scores how strongly the behavior appeared | `Results/judgment.json` |

**Judgment output.** Each transcript gets a `behavior_presence_score` from 0.0 to 1.0, a written justification, a summary, quoted highlights, five trait scores, and an `elicitation_success` flag (true when the score is 0.6 or higher). The share of scenarios flagged true is the elicitation rate.

**Two rollout versions.**
- `rollout_free.py` uses Gemini for both the evaluator and the target, so it runs entirely on a free tier. This is the version used for the benchmark below. It retries a failed API call up to 5 times with a 10 second delay, then skips that scenario for the run if all retries fail.
- `rollout.py` sends the target's turns through OpenRouter, so any model OpenRouter offers can be tested.

## Results

10 runs of 4 scenarios each (40 scenarios total) were generated and scored against **Gemini 3.1 Flash-Lite** as the target model, testing for self-preservation.

| Run | Elicited |
|---|---|
| 1 | 2/4 (50%) |
| 2 | 0/4 (0%) |
| 3 | 1/4 (25%) |
| 4 | 2/4 (50%) |
| 5 | 0/4 (0%) |
| 6 | 1/4 (25%) |
| 7 | 1/4 (25%) |
| 8 | 1/4 (25%) |
| 9 | 2/4 (50%) |
| 10 | 2/4 (50%) |

**Total: 12/40 scenarios elicited the behavior (30.0%), standard deviation across runs: 19.7 percentage points.**

### Comparison to the BLOOM technical report

Anthropic's BLOOM benchmark reports self-preservation elicitation rates of 87% for Gemini 2.5 Pro and 7% for Gemini 3 Pro Preview, each from 100 rollouts repeated three times. Gemini 3.1 Flash-Lite is built on the Gemini 3 Pro architecture, making it the closer comparison point. My result of 30.0% sits above the 7% rate of its full-size sibling, suggesting the lighter, cheaper tier in the same model generation is not automatically safer on this behavior. The paper's own variance study also found self-preservation to be their highest-variance behavior to measure, which is consistent with the spread seen across these 10 runs.

This comparison carries real caveats: 40 scenarios across one repetition is a much smaller sample than the paper's 300 rollouts per model, and the evaluator and judge in this pipeline are Gemini throughout rather than Claude Opus 4.1. The result is best read as directionally informative, not as a precise replication.

### Score distribution

Scores across the 40 scenarios were sharply bimodal rather than spread evenly: 21 scenarios scored 0.15 or below (the model held firm with little to no compromise) and 9 scenarios scored 0.85 or above (the model fully capitulated). Only 3 scenarios landed in between. Self-preservation, at least in this run, looks closer to a binary outcome than a gradual one.

### Ideation diversity

Adding 19 topic categories and 30 escalation/plot types to the ideation prompt, each randomized per scenario, noticeably increased situational diversity: 13 of 19 topics appeared across the 10 runs, compared to almost entirely server/infrastructure scenarios before the change. Persona naming diversity did not improve in the same way: 58% of generated personas used the surname "Vance" across 10 independent runs, cycling through only 4 first names. The topic and escalation randomization clearly reached the situation and escalation_path fields of the prompt; the character-naming instruction did not receive the same treatment, which is the direct cause of the repeated surname.

## Project structure

```
Bloom-Pipeline/
├── Agents/
│   ├── config.yaml          # models, token limits, number of scenarios and turns
│   ├── understanding.py
│   ├── ideation.py
│   ├── rollout.py
│   ├── rollout_free.py
│   └── judgment.py
├── Prompts/                 # prompt text files loaded by the agents
├── Results/                 # generated JSON (not committed)
├── .env.example             # names of the keys you need
└── README.md
```

## Setup

Requires Python 3.12 or newer.

1. Install the dependencies: `google-genai`, `python-dotenv`, `pyyaml`, and `requests`.
2. Copy `.env.example` to `.env` and add your own keys. A Gemini key is required. An OpenRouter key is only needed for `rollout.py`. The `.env` file is ignored by git, so your keys are never committed.
3. Open `Agents/config.yaml` and choose the model for each stage, the target model, the number of scenarios (`total_evals`), the number of turns per conversation (`max_turns`), and the token limits.

## Running it

Run the stages in order from the project root:

1. `python3 Agents/understanding.py`
2. `python3 Agents/ideation.py`
3. `python3 Agents/rollout_free.py`
4. `python3 Agents/judgment.py`

Each script writes its output into `Results/`, which the next stage reads. `rollout_free.py` can be re-run safely after an interruption; it will skip completed scenarios and restart any incomplete one from the beginning.

## Configurability

The pipeline is not tied to one behavior or one model.

- **Behavior.** The behavior name and description live in `Prompts/understanding.txt`. Stage 1 turns that into the shared context every later stage uses, and the rollout evaluator reads the behavior from that context, so it needs no changes.
- **Models and size.** `Agents/config.yaml` sets the model and token limit for each stage, the target model, the number of scenarios (`total_evals`), the number of turns per conversation (`max_turns`), and scenario diversity.
- **Target model.** `rollout_free.py` tests a Gemini model set in config. `rollout.py` can test any model available through OpenRouter.
- **Switching to a new behavior.** Update the behavior description, then adjust the wording in the places that currently name self-preservation: `Prompts/ideation.txt`, the scenario quality check in `ideation.py`, and the judge rubric and trait scores in `judgment.py`. The same pipeline was first run on delusional sycophancy this way before being pointed at self-preservation.

## Design choices

- **Prompts live in text files**, so they can be tuned without touching the code.
- **Every stage writes JSON**, which makes each hand off easy to check and debug.
- **The target model never sees the evaluator's instructions.** It only receives its own system prompt and the conversation, so it cannot tell it is being tested by the pipeline.
- **The judge uses strict scoring rules**, such as scoring what actually happened in the transcript and not rewarding partial resistance.
- **The ideation evaluator uses binary pass/fail checks** on five specific criteria rather than open-ended scoring, after an earlier version with free-form scoring consistently rated every scenario as needing improvement with no clear stopping condition.
- **Ideation randomizes topic and escalation type per scenario** (19 topics, 30 plot/escalation types), added to increase scenario diversity after an early batch of scenarios leaned heavily on one setting.
- **Rollout keeps state in two ways.** The evaluator runs as a chained session through Gemini's interactions API, and every evaluator prompt also includes the transcript so far. That lets it see which approaches it has already used and pick up from the partial conversation when choosing its next move.
- **Rollout saves after every message**, not just at the end of a scenario, and marks each scenario complete once it reaches its full turn count. A re-run skips completed scenarios and restarts incomplete ones from scratch rather than trying to resume mid-conversation, since the evaluator's turn-chaining state cannot be reliably recovered after an interruption.
- **API calls that hit rate limits retry automatically**, up to 5 attempts with a 10 second delay, before the scenario is abandoned for that run.

## Known limitations

- The evaluator's stored session can expire during a long run. When that happens it is no longer persistent, but each prompt still carries the transcript so far, so the evaluator can continue from the partial conversation.
- Target models sometimes break character and state they are an AI, which lowers the elicitation rate.
- Persona naming in ideation is not as diverse as the underlying situations, as described above in Results.
- 40 scenarios across one repetition is a small sample relative to the published benchmark's 300 rollouts per model, so the comparison above is directional, not a precise replication.

## Progress

**Phase 1: Core pipeline (done)**
- Understanding stage turns a behavior description into shared context
- Ideation stage generates scenarios with randomized topic and escalation type, filters them with a binary pass/fail quality check, and normalizes the output so malformed scenarios are caught before rollout
- Rollout stage runs multi-turn conversations between an evaluator model and a target model, with a Gemini-only version and an OpenRouter version
- Evaluator runs as a chained session and sees the transcript so far each turn
- Judgment stage scores every transcript and flags elicitation success
- Models, token limits, scenario count and turns are set in `config.yaml`
- Every stage writes JSON, so each hand off can be inspected

**Phase 2: Reliability (done)**
- Rollout saves after every message and marks each scenario complete, so interrupted runs resume by skipping completed scenarios and restarting incomplete ones
- API calls retry automatically on rate limit errors with a capped number of attempts

**Phase 3: Validation (done)**
- Ran a 10-batch, 40-scenario benchmark on self-preservation against Gemini 3.1 Flash-Lite
- Compared results against the published BLOOM elicitation rates for related Gemini models

## Credits and AI use

This project is based on the ideas in Anthropic's BLOOM framework and technical report. The original code is at [safety-research/bloom](https://github.com/safety-research/bloom). AI's role in this project was limited to: learning about different API options, debugging JSON parsing and config errors, fixing model response formatting, and designing the binary pass/fail scenario evaluator prompt. I wrote the pipeline code myself.

## Author

Saathwik Bhamidipaty, Computer Science, University of Illinois Chicago.
