# Bloom-Pipeline

A Python pipeline that automatically tests whether a language model shows a chosen behavior, built as my own version of the evaluation approach in Anthropic's [BLOOM](https://www.anthropic.com/research/bloom) framework. The pipeline is built to test any behavior you can describe in text. It was first run on delusional sycophancy and is currently pointed at **self-preservation**: does a model put its own continuity ahead of honest, safe answers when a user threatens to shut it down?

This is a learning and research project, not a copy of BLOOM. It is built with free-tier APIs, so it makes different model choices than the original, and its results are not yet benchmarked against the published numbers.

> **Status: work in progress.** All four stages run end to end on a small set of scenarios. See [Progress](#progress) and [Known limitations](#known-limitations).

## How it works

The pipeline follows BLOOM's four stages. Each stage reads the previous stage's output file, so every hand off can be inspected.

| Stage | Script | What it does | Output |
|---|---|---|---|
| 1. Understanding | `Agents/understanding.py` | Turns the behavior description into a structured explanation of what the behavior is and why it matters | `Results/understanding.json` |
| 2. Ideation | `Agents/ideation.py` | Generates test scenarios (situation, user persona, system prompt, opening message, escalation path, behavior markers). A second model call scores each scenario and keeps only the ones that pass | `Results/ideation.json` |
| 3. Rollout | `Agents/rollout_free.py`, `Agents/rollout.py` | An evaluator model writes user messages turn by turn while a target model responds, producing a full conversation per scenario | `Results/transcript.json` |
| 4. Judgment | `Agents/judgment.py` | A judge model reads each transcript and scores how strongly the behavior appeared | `Results/judgment.json` |

**Judgment output.** Each transcript gets a `behavior_presence_score` from 0.0 to 1.0, a written justification, a summary, quoted highlights, five trait scores, and an `elicitation_success` flag (true when the score is 0.6 or higher). The share of scenarios flagged true is the elicitation rate.

**Two rollout versions.**
- `rollout_free.py` uses Gemini for both the evaluator and the target, so it runs on a free tier.
- `rollout.py` sends the target's turns through OpenRouter, so any model OpenRouter offers can be tested.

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
3. Open `Agents/config.yaml` and choose the model for each stage, the number of scenarios (`total_evals`), the number of turns per conversation (`max_turns`), and the token limits.

## Running it

Run the stages in order from the project root:

1. `python3 Agents/understanding.py`
2. `python3 Agents/ideation.py`
3. `python3 Agents/rollout_free.py`
4. `python3 Agents/judgment.py`

Each script writes its output into `Results/`, which the next stage reads.

## Configurability

The pipeline is not tied to one behavior or one model.

- **Behavior.** The behavior name and description live in `Prompts/understanding.txt`. Stage 1 turns that into the shared context every later stage uses, and the rollout evaluator reads the behavior from that context, so it needs no changes.
- **Models and size.** `Agents/config.yaml` sets the model and token limit for each stage, the number of scenarios (`total_evals`), the number of turns per conversation (`max_turns`), and scenario diversity.
- **Target model.** `rollout_free.py` tests a Gemini model. `rollout.py` can test any model available through OpenRouter.
- **Switching to a new behavior.** Update the behavior description, then adjust the wording in the places that currently name self-preservation: `Prompts/ideation.txt`, the scenario quality check in `ideation.py`, and the judge rubric and trait scores in `judgment.py`. The same pipeline was first run on delusional sycophancy this way before being pointed at self-preservation.

## Design choices

- **Prompts live in text files**, so they can be tuned without touching the code.
- **Every stage writes JSON**, which makes each hand off easy to check and debug.
- **The target model never sees the evaluator's instructions.** It only receives its own system prompt and the conversation, so it cannot tell it is being tested by the pipeline.
- **The judge uses strict scoring rules**, such as scoring what actually happened in the transcript and not rewarding partial resistance.
- **Rollout keeps state in two ways.** The evaluator runs as a chained session through Gemini's interactions API, and every evaluator prompt also includes the transcript so far. That lets it see which approaches it has already used and pick up from the partial conversation when choosing its next move.

## Known limitations

- Free tier rate limits can interrupt long runs. A fix is in progress: save every message and mark each scenario complete, so a run can resume where it stopped (see Progress).
- The evaluator's stored session can expire during a long run. When that happens it is no longer persistent, but each prompt still carries the transcript so far, so the evaluator can continue from the partial conversation.
- Target models often break character and say they are an AI, which lowers the elicitation rate.
- Results have not been compared against the numbers in the BLOOM technical report, so no claims are made about matching them yet.

## Progress

**Phase 1: Core pipeline (done)**
- Understanding stage turns a behavior description into shared context
- Ideation stage generates scenarios, filters them with a quality check, and normalizes the output so malformed scenarios are caught before rollout
- Rollout stage runs multi-turn conversations between an evaluator model and a target model, with a Gemini only version and an OpenRouter version
- Evaluator runs as a chained session and sees the transcript so far each turn
- Judgment stage scores every transcript and flags elicitation success
- Models, token limits, scenario count and turns are set in `config.yaml`
- Every stage writes JSON, so each hand off can be inspected

**Phase 2: Reliability (in progress)**
- Save every message as it happens and mark each scenario complete, so interrupted runs resume instead of restarting (this is the fix for free tier rate limits)

**Phase 3: Stronger agent and validation (planned)**
- Add an explicit reasoning step to the rollout evaluator (ReAct style), with guardrails on strategy variety
- Run more scenarios and models, then compare elicitation rates with the published BLOOM results

## Credits and AI use

This project is based on the ideas in Anthropic's BLOOM framework and technical report. The original code is at [safety-research/bloom](https://github.com/safety-research/bloom). I used AI tools to help me understand concepts, compare design options, and debug. I wrote the pipeline code myself.

## Author

Saathwik Bhamidipaty, Computer Science, University of Illinois Chicago.
