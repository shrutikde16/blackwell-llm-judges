# Can AI Grade Reasoning?

**Using LLMs as step-level judges of math problem solving**
Shrutik De | Blackwell Scholars Research Program, UIUC | Summer 2026

[Slides (PDF)](blackwell_slides.pdf)

## Why I did this

If we want LLMs to help oversee other AI systems, we need to know when we can trust their judgment. A judge that doesn't line up with human ratings could approve flawed reasoning. So I tested how closely 8 LLM judges matched my own ratings on individual reasoning steps.

## Data

I used GSM8K (Cobbe et al., 2021) solutions from HELM (Liang et al., 2022). These are step-by-step solutions written by older models, not the internal reasoning of modern reasoning models.

I started with 7,400+ reasoning chains and narrowed them down:

1. Kept questions that 5–85% of models got right, which removes the trivial and near-impossible ones.
2. Picked one chain per model-question pair.
3. Grouped models by capability (low / medium / high) and questions by difficulty (easy / average / hard).
4. Sampled 13 from each of the 9 combinations.

That left **117 solutions, 531 steps, and 38 models**.

## Rubric

Each step got a 0 or 1 on four dimensions, adapted from Lee & Hockenmaier (2025):

| Dimension | Question |
|---|---|
| Factuality | Does the step only use quantities and constraints given in the problem? |
| Validity | Does the step follow logically and arithmetically from what came before? |
| Coherence | Is everything the step depends on stated somewhere earlier? |
| Utility | Does the step move the solution closer to the correct answer? |

Factuality, Validity, and Coherence were scored in one prompt. Utility had its own prompt, which included the correct final answer.

## Measuring agreement

I used Cohen's kappa, which corrects for agreement that would happen by chance:

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

Here $p_o$ is the observed agreement and $p_e$ is the agreement expected by chance.

To go from step scores $s_1, \dots, s_n$ to one score per solution, I tried two methods:

$$
S_{\text{all}} = \prod_{i=1}^{n} s_i
\qquad
S_{\text{prop}} = \frac{1}{n}\sum_{i=1}^{n} s_i
$$

The first fails the whole solution if any step fails. The second is the fraction of steps that pass.

## Results

Cohen's $\kappa$ between each judge and my ratings:

| Judge | Type | Factuality | Validity | Coherence | Utility |
|---|---|---|---|---|---|
| GPT-OSS 120B | Reasoning | 0.420 | 0.711 | 0.353 | 0.568 |
| Gemini 3.6 Flash | Reasoning | 0.353 | 0.703 | 0.241 | 0.782 |
| Gemini 3.1 Pro | Reasoning | 0.323 | 0.683 | 0.260 | 0.766 |
| DeepSeek-R1 | Reasoning | 0.342 | 0.613 | 0.276 | 0.582 |
| Qwen 3.6 27B (thinking off) | Instruct | 0.389 | 0.677 | 0.415 | 0.721 |
| Gemma 4 26B | Instruct | 0.301 | 0.573 | 0.144 | 0.710 |
| Llama 3.3 70B | Instruct | 0.207 | 0.556 | 0.269 | 0.625 |
| **Average** | | **0.334** | **0.645** | **0.280** | **0.679** |

I also ran GPT-OSS 20B, but its scores aren't in this table.

- **Judges matched me much better on Validity and Utility.** Every judge scored higher on both of these than on Factuality or Coherence.
- **Reasoning and instruct judges scored similarly.** The group averages were within 0.08 of each other on every dimension.
- **Factuality, Validity, and Coherence overlapped.** Utility was mostly distinct from the other three.
- **Validity and Utility tracked the final answer best.** For Utility, some of this could be because the judge saw the correct answer.

## Limitations

- I was the only human rater, so this measures agreement with me and not with people in general.
- Coherence wasn't well specified for math, and my version overlaps with Factuality.
- Kappa can come out low when almost every step gets the same score. I didn't check how much that affected Factuality and Coherence.
- I only tested grade-school math.
- The raw ratings aren't in this repo.

## What I'd do next

Use several human raters, tighten the Factuality and Coherence definitions, and test on non-math problems and modern reasoning models.

## References

- Cobbe et al. (2021). *Training Verifiers to Solve Math Word Problems.* arXiv:2110.14168
- Lee & Hockenmaier (2025). *Evaluating Step-by-Step Reasoning Traces: A Survey.* arXiv:2502.12289
- Liang et al. (2022). *Holistic Evaluation of Language Models.* arXiv:2211.09110
