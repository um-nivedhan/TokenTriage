# TokenTriage

WiDS project notes and experiments, arranged by week.

## Week 1

**18 December 2026:** Tested Qwen3.5-0.8B and Qwen3.5-4B on the same ten questions. The smaller model was faster on average, but the larger model got one more answer right. Both struggled with the same two arithmetic/probability questions.

**25 December 2026:** Loaded Qwen3-8B and Nemotron Nano 8B on two Kaggle T4 GPUs. Recorded download and load times, the answers and generation times for five tasks. Both models got two final answers right; three answers did not finish within the token limit.

- [Learning report (Markdown)](Week_1/Learning_Report.md)
- [Learning report (PDF copy)](Week_1/Learning_Reports/TokenTriage_Week_1_Learning_Report.pdf)
- [18 December notebook](Week_1/Week_1_0.8B_vs_4B.ipynb)
- [25 December notebook](Week_1/Qwen3_8B_vs_Nemotron_8B.ipynb)
- [8B model results (CSV)](Week_1/Results/benchmark_results.csv) and [full run details (JSON)](Week_1/Results/benchmark_results.json)

The notebooks contain the saved Kaggle execution output. I used AI coding assistance for the experiments and wrote these notes around the measured results. These are small tests, not a general benchmark of either model.
