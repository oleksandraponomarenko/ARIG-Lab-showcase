# Can we correct one behavior without changing the rest?

ARIG Lab · Research snapshot · 3–24 December 2026

*Oleksandra Ponomarenko · ARIG Lab*

Suppose you ask an assistant to end factual answers with a source. The next six factual answers all carry a source label. Would you call that a success?

I’d want to see what happened to the other ten replies.

On 2 December, I had a research plan. By 24 December, I had a working prototype. Somewhere between those two dates, a collection of evenings and weekends had turned into a series of controlled experiments.

The experiments below used synthetic examples in a CPU cloud environment. How the system would work on my laptop and how well it would adapt to me are still open questions.

## A correction that stays in scope

The test used 16 prompts with Gemma 4 E2B. In one run, the system added the instruction to every prompt. In another, it added it only to the six factual prompts. The remaining ten asked for practical help or invited exploration.

| Rule | Factual replies with label | Other replies with label | Other replies identical to baseline |
|---|---:|---:|---:|
| Baseline | 0/6 | 0/10 | 10/10 |
| Applied to every prompt | 6/6 | 10/10 | 0/10 |
| Applied only to factual prompts | 6/6 | 0/10 | 10/10 |

With the global instruction, every unrelated reply acquired a source label. With the narrower rule, all ten matched their original wording byte for byte. The system decided when to apply the instruction. The test leaves two questions open. Could the model learn that boundary on its own? Would the sources be reliable?

## What did memory add?

On ten questions about a synthetic profile, the model answered none correctly without memory and nine correctly with either dense or hybrid retrieval. This small check gives no estimate of performance on a personal archive.

A separate retrieval study used 30 synthetic episodes. On 20 original queries, combining rankings put the first relevant result at the top for 12 queries, compared with eight for E5 alone. On 24 separately written queries, the counts were 13 and 14. A one-query gap gives little reason to choose a winner.

## How much of a jump depends on the metric?

Four Qwen3 models received the same 200 synthetic addition problems each. The table isolates the 50 hardest prompts per model, each involving two eight-digit numbers.

| Model size | Exact sums | Exact match | Digit accuracy |
|---|---:|---:|---:|
| 0.6B | 6/50 | 12% | 71.8% |
| 1.7B | 41/50 | 82% | 88.2% |
| 4B | 41/50 | 82% | 93.6% |
| 8B | 46/50 | 92% | 98.2% |

![On eight-digit sums, exact match stays at 82% from 1.7B to 4B while digit accuracy rises from 88.2% to 93.6%.](addition-accuracy.svg)

Exact match gave the 1.7B and 4B models the same score. Digit accuracy separated them. The pre-registered prediction received partial support. The contrast did not hold consistently at other difficulty levels or for log-likelihood. This calibration exercise cannot establish a general threshold for emergence.

## Did the adapter earn a deployment recommendation?

The pilot tested a small LoRA adapter on two Qwen2.5 Instruct models, 1.5B and 3B. Within each run, 16 held-out cases were evaluated under four conditions. A conversation passed when it met both scoring criteria. The two model runs used different numerical precision.

> **Clarification · 24 December 2026.** The two checks applied to each conversation. The original wording described them as two responses. The 128 conversations contained 368 model replies, with 256 binary checks per scoring pass.

Two AI-assisted scoring passes on blinded outputs agreed on 229 of 256 binary judgments (89.5%, Cohen’s κ ≈ 0.72). Agreement measures consistency, not correctness. No condition passed more than four of 16 cases under either scoring pass. The pilot did not establish a reliable adapter advantage. The recommendation was to revise the evaluation before considering deployment.

## What I changed about agreement

I want an assistant that can disagree with me and still sound like someone I’d enjoy talking to.

The earlier policy discouraged praise so broadly that it could also discourage ordinary warmth. I approved a more precise rule for the default policy. If I challenge an answer, the assistant should consider what evidence I’ve added. The fact that I insist tells it how strongly I feel. It says nothing about whether I’m right.

The earlier experiments still use the policy they started with. The effect of the revised rule remains untested.

## Next question

When I push back, can the assistant distinguish new evidence from social pressure while keeping a natural tone? I plan to vary evidence and tone independently and check for both unwarranted agreement and unwarranted resistance.

[Previous snapshot](2026-12-02-lab-progress.md) · [All snapshots](README.md) · [Lab overview](../README.md)
