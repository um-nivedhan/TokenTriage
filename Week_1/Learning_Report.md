# TokenTriage - Week 1 Learning Report

## Getting the models running

On 18 December 2026, the first task was to get an open-weight language model running on a GPU and see how its size affects its answers. I used Kaggle and Hugging Face to set up two models, Qwen3.5-0.8B and Qwen3.5-4B. An AI coding assistant helped with the setup and notebook; the run and the results are saved in my Kaggle account.

Both models answered the same ten questions on a Tesla T4 GPU in FP16. The smaller model was unloaded before loading the larger one. Thinking mode was disabled, the output limit was 64 new tokens, and the first warm-up answer was not scored. The timer measured generation, not model download or loading.

Table 1. Accuracy and generation time for the two smaller models.

| Model | Correct | Median generation time |
| --- | --- | --- |
| Qwen3.5-0.8B | 6/10 | 0.823 s |
| Qwen3.5-4B | 7/10 | 0.95235 s |

I did not expect the larger model to return a parcel's weight when asked for its ID, but it did. The smaller one correctly returned Z17. The 4B model did better on a rate calculation and arranging items in order. Both models missed the discount and shipping calculation (the correct answer was Rs. 224) and the probability of drawing two blue balls without replacement (2/15).

One answer from the 0.8B model got the conclusion right but gave an inconsistent explanation: it said the departure time was missing when the question gave 10:00. The first scoring accepted the conclusion and counted 6/10. A stricter interpretation gives 5/10. The larger model's score stays at 7/10.

## Trying 8B reasoning models

On 25 December 2026, I used an AI-assisted Kaggle notebook to try the official Qwen3-8B and NVIDIA Llama-3.1-Nemotron-Nano-8B-v1. Both sets of weights were downloaded and loaded across two Tesla T4 GPUs using FP16 without CPU offloading or quantization. The batch took 587.4 seconds.

Table 2. Results of the 8B model runs.

| Measurement | Qwen3-8B | Nemotron Nano 8B |
| --- | --- | --- |
| Weights downloaded | 16.382 GB | 16.061 GB |
| Download time | 60.012 s | 67.942 s |
| Load time | 55.167 s | 49.456 s |
| Median generation | 40.062 s | 37.285 s |
| Mean generation | 37.666 s | 22.688 s |
| Correct final answers | 2/5 | 2/5 |
| Truncated before final | 3/5 | 3/5 |

I enabled thinking in Qwen and used the system instruction 'detailed thinking on' for Nemotron. Each had an unscored warm-up. I used temperature 0.6, top-p 0.95, top-k 20 and a 512-token limit. A fixed seed for each question kept the settings consistent. Both models answered the same prompts.

### Answers recorded

1. Order code B71 was corrected to C82. Expected C82. Qwen: FINAL: C82 (39.965 s, 512 tokens). Nemotron: C82 (0.935 s, 13 tokens).

2. A Rs. 800 product gets 15% off and then a 5% tax. Expected Rs. 714. Qwen (40.276 s) and Nemotron (37.441 s) both reached 512 tokens before producing a final answer.

3. Probability of two blue balls drawn without replacement from five red and three blue. Expected 3/28. Both stopped before a final answer: Qwen 40.062 s, Nemotron 37.285 s.

4. All A are B and no B are C. Can any A be C? Expected No. Qwen: No (27.841 s, 359 tokens). Nemotron: No (0.302 s, 4 tokens).

5. X makes 12 units/hour and Y makes 8. Both run for two hours, then only X continues. Total time for 64 units? Expected 4 hours. Neither reached a final answer: Qwen 40.188 s, Nemotron 37.479 s, both 512 tokens.

## What I learned

The bigger model is not automatically better on every task. It is also important to distinguish a wrong answer from one that never finishes. In the second experiment, Nemotron answered two simple questions much faster, but both models exhausted the token limit on the other three. This is not evidence that either model cannot solve those questions. A follow-up would test a larger token budget.

For TokenTriage, I want to understand whether a cheap model can decide when to hand a question to a slower model. Simple lookups should not always require long reasoning. Calculations with unambiguous inputs may also be better suited to a calculator. For the next week, I plan to test whether next-token probabilities predict correctness on multiple-choice questions. The present experiments are small, so the results are observations rather than general conclusions.

## Notebooks

[Week 1: Qwen3.5 0.8B versus 4B](https://www.kaggle.com/code/umnivedhan/tokentriage-week-1-0-8b-vs-4b?scriptVersionId=384692887)

[Extra experiment: Qwen3-8B versus Nemotron Nano 8B](https://www.kaggle.com/code/umnivedhan/tokentriage-gpu-model-loading?scriptVersionId=388041110)
