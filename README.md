Supplementary materials for ASRU 2025 submission "LLM-Based Dictation Detection from Doctor-Patient Conversations"

## Abstract
Clinical ambient documentation systems need to detect dictation from doctor-patient conversations to ensure critical statements are properly recorded. Existing methods struggle to detect dictation interleaved within conversational exchanges. We investigated LLM-based approaches: zero-shot, multi-shot, manual/auto prompt tuning, and supervised fine-tuning for medical dictation detection. A word alignment-based method is proposed to mitigate ASR errors and LLM hallucinations while performing utterance- and word-level evaluation. Supervised fine-tuning of a Qwen2-1.5B LLM achieves the best performance: 90.4\% utterance-level and 86.8\% word-level macro F1 on manual transcripts, with minimal loss on ASR. This surpasses Claude 3.5 Sonnet with auto-tuned prompts and multiple in-context learning examples, though the latter requires much less training data. We release model outputs on the ACI-Bench dataset, providing the first open resource for the evaluation of medical dictation detection.

## Supplementary Materials Overview
```
.
├── README.txt
├── prompts/
│   ├── sft_prompt.txt
│   ├── manual_prompt.json
│   ├── default_prompt_stage1.json
│   ├── default_prompt_stage2.json
│   ├── claude_3p5_sonnet_v1_zero_shot_stage1.json
│   └── claude_3p5_sonnet_v1_zero_shot_stage2.json
└── aci_bench_output/
    ├── claude35sonnet_few_shot_dictation.jsonl
    ├── claude35sonnet_zero_shot_dictation.jsonl
    └── qwen2_1_5b_sft_dictation.jsonl
```

`prompts/` folder contains different variants of LLM prompts used in this work. Specifically:
 - `sft_prompt.txt` contains the prompt used in the dataset for supervised fine-tuning of Qwen series of models;
 - `manual_prompt.json` includes the hand-written 1-stage, zero-shot prompt developed for Claude 3.5 Sonnet v1 as task model for dictation detection;
 - `default_prompt_stage1.json` and `default_prompt_stage2.json` are dspy-initialized bare minimum starter prompts for dictation detection;
 - `claude_3p5_sonnet_v1_zero_shot_stage1.json` and `claude_3p5_sonnet_v1_zero_shot_stage2.json` are 2-stage, zero-shot prompt templates automatically tuned for Claude 3.5 Sonnet v1 for dictation detection using dspy 2.6.2.
 - We could not provide prompts with few-shot examples as they include proprietary data.

`aci_bench_results/` folder includes:
 - `claude35sonnet_few_shot_dictation.jsonl`: outputs from Claude 3.5 Sonnet v1 using the optimized Auto 2-stage, 5-shot prompt. 
 - `claude35sonnet_zero_shot_dictation.jsonl`: outputs from Claude 3.5 Sonnet v1 using the optimized Auto 2-stage, 0-shot prompt.
 - `qwen2_1_5b_sft_dictation.jsonl`: outputs from the Qwen2-1.5B fine-tuned model.
Each row corresponds to one example in the official ACI-Bench dataset, with raw model outputs in column `detection` and the output mapped to original transcript using the proposed alignment algorithm in column `mapped_detection`.

## Extended Table
Tables in the original paper omits confidence intervals due to space constraints. Here we provide the extended Table 2 and Table 5 with 95\% confidence intervals for all metrics.

<p><em>Table II. Overall utterance- and word-level metrics over test set. Best scores from both manual and ASR transcripts are shown in bold. All results are after additional rule-based filtering.</em></p>

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Input</th>
      <th>Utterance P</th>
      <th>Utterance R</th>
      <th>Utterance F1</th>
      <th>Word P</th>
      <th>Word R</th>
      <th>Word F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Keyword-based detector <a href="https://doi.org/10.1109/ASRU51503.2021.9688118">(Schaaf et al., 2021)</a></td>
      <td>Manual</td>
      <td>78.2 (74.1, 82.4)</td>
      <td>43.6 (39.5, 47.9)</td>
      <td>56.0 (51.5, 60.6)</td>
      <td>55.0 (51.2, 59.3)</td>
      <td>44.6 (40.6, 48.9)</td>
      <td>49.2 (45.3, 53.6)</td>
    </tr>
    <tr>
      <td>In-house ASR <a href="https://www.isca-archive.org/interspeech_2025/kim25k_interspeech.html">(Kim et al., 2025)</a></td>
      <td>ASR</td>
      <td>55.2 (51.5, 58.9)</td>
      <td>87.2 (85.0, 89.4)</td>
      <td>67.6 (64.1, 71.0)</td>
      <td>51.7 (48.4, 55.2)</td>
      <td>88.6 (86.5, 90.8)</td>
      <td>65.3 (62.1, 68.6)</td>
    </tr>
    <tr>
      <td rowspan="2">Claude 3.5 Sonnet v1<br>(Manual 1-stage, 0-shot)</td>
      <td>Manual</td>
      <td>66.4 (62.4, 70.2)</td>
      <td>87.8 (85.8, 89.8)</td>
      <td>75.6 (72.2, 78.8)</td>
      <td>60.9 (57.5, 64.4)</td>
      <td>90.3 (88.6, 92.1)</td>
      <td>72.7 (69.7, 75.8)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>66.2 (62.4, 70.1)</td>
      <td>86.1 (83.8, 88.3)</td>
      <td>74.9 (71.5, 78.2)</td>
      <td>60.9 (57.4, 64.6)</td>
      <td>88.3 (86.3, 90.3)</td>
      <td>72.1 (68.9, 75.3)</td>
    </tr>
    <tr>
      <td rowspan="2">Llama 3.3 70B Instruct<br>(Auto 2-stage, 5-shot)</td>
      <td>Manual</td>
      <td>92.2 (90.2, 94.2)</td>
      <td>82.3 (79.5, 85.2)</td>
      <td>87.0 (84.5, 89.5)</td>
      <td>78.9 (75.7, 81.7)</td>
      <td>83.9 (81.2, 86.7)</td>
      <td>81.3 (78.4, 84.1)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>87.9 (85.3, 90.2)</td>
      <td>81.4 (78.5, 84.2)</td>
      <td>84.5 (81.8, 87.1)</td>
      <td>76.4 (73.2, 79.3)</td>
      <td>83.3 (80.6, 86.1)</td>
      <td>79.7 (76.7, 82.6)</td>
    </tr>
    <tr>
      <td rowspan="2">Claude 3.5 Sonnet v1<br>(Auto 2-stage, 5-shot)</td>
      <td>Manual</td>
      <td><strong>94.3</strong> (92.6, 96.0)</td>
      <td>86.8 (84.2, 89.4)</td>
      <td><strong>90.4</strong> (88.2, 92.6)</td>
      <td><strong>82.7</strong> (80.1, 85.2)</td>
      <td>88.2 (85.7, 90.5)</td>
      <td>85.3 (82.8, 87.8)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td><strong>88.2</strong> (85.9, 90.5)</td>
      <td>86.7 (84.0, 89.1)</td>
      <td>87.4 (84.9, 89.8)</td>
      <td><strong>80.1</strong> (77.5, 82.7)</td>
      <td>88.6 (86.2, 90.8)</td>
      <td>84.1 (81.6, 86.5)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B<br>(SFT on manual + ASR transcripts)</td>
      <td>Manual</td>
      <td>88.7 (86.5, 90.9)</td>
      <td><strong>92.0</strong> (90.2, 93.8)</td>
      <td><strong>90.4</strong> (88.3, 92.3)</td>
      <td>81.4 (78.9, 83.7)</td>
      <td><strong>93.0</strong> (91.2, 94.7)</td>
      <td><strong>86.8</strong> (84.6, 88.8)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>86.4 (83.9, 88.8)</td>
      <td><strong>88.8</strong> (86.8, 90.8)</td>
      <td><strong>87.5</strong> (85.3, 89.8)</td>
      <td>79.3 (76.9, 81.8)</td>
      <td><strong>90.2</strong> (88.2, 92.1)</td>
      <td><strong>84.4</strong> (82.2, 86.6)</td>
    </tr>
  </tbody>
</table>

<p><em>Table V. Ablation study based on the highest-scoring approach for SFT (Qwen2-1.5B, manual + ASR transcripts without speaker labels).</em></p>

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Input</th>
      <th>Utterance P</th>
      <th>Utterance R</th>
      <th>Utterance F1</th>
      <th>Word P</th>
      <th>Word R</th>
      <th>Word F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Qwen2-1.5B<br>(Baseline, manual + ASR transcripts)</td>
      <td>Human</td>
      <td>88.7 (86.5, 90.9)</td>
      <td>92.0 (90.2, 93.8)</td>
      <td><strong>90.4</strong> (88.3, 92.3)</td>
      <td>81.4 (78.9, 83.7)</td>
      <td>93.0 (91.2, 94.7)</td>
      <td><strong>86.8</strong> (84.6, 88.8)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>86.4 (83.9, 88.8)</td>
      <td>88.8 (86.8, 90.8)</td>
      <td><strong>87.5</strong> (85.3, 89.8)</td>
      <td>79.3 (76.9, 81.8)</td>
      <td>90.2 (88.2, 92.1)</td>
      <td>84.4 (82.2, 86.6)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B<br>(Manual transcripts only)</td>
      <td>Human</td>
      <td>88.8 (86.4, 90.9)</td>
      <td>90.7 (88.7, 92.6)</td>
      <td>89.7 (87.5, 91.8)</td>
      <td>80.7 (78.2, 83.0)</td>
      <td>92.0 (90.1, 93.8)</td>
      <td>86.0 (83.7, 88.1)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>82.0 (79.2, 84.9)</td>
      <td>90.6 (88.7, 92.5)</td>
      <td>86.1 (83.7, 88.5)</td>
      <td>76.1 (73.4, 78.8)</td>
      <td><strong>91.7</strong> (89.9, 93.5)</td>
      <td>83.2 (80.8, 85.5)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B<br>(Manual transcripts w/ speaker info)</td>
      <td>Human</td>
      <td>86.6 (83.8, 89.2)</td>
      <td><strong>92.8</strong> (91.1, 94.5)</td>
      <td>89.6 (87.3, 91.7)</td>
      <td>79.5 (76.8, 82.1)</td>
      <td><strong>93.9</strong> (92.3, 95.5)</td>
      <td>86.1 (83.9, 88.3)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>80.0 (77.0, 82.7)</td>
      <td>89.4 (87.3, 91.4)</td>
      <td>84.4 (81.8, 86.8)</td>
      <td>73.8 (70.9, 76.6)</td>
      <td>90.4 (88.4, 92.3)</td>
      <td>81.3 (78.7, 83.7)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B<br>(ASR transcripts only)</td>
      <td>Human</td>
      <td>80.4 (77.3, 83.3)</td>
      <td>92.0 (90.0, 93.8)</td>
      <td>85.8 (83.2, 88.2)</td>
      <td>74.8 (72.0, 77.7)</td>
      <td>92.9 (90.9, 94.6)</td>
      <td>82.8 (80.4, 85.3)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>87.8 (85.2, 90.0)</td>
      <td>87.0 (84.8, 89.2)</td>
      <td>87.4 (85.0, 89.6)</td>
      <td>80.8 (78.4, 83.2)</td>
      <td>88.6 (86.6, 90.6)</td>
      <td>84.5 (82.3, 86.8)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B-Instruct<br>(Before SFT)</td>
      <td>Human</td>
      <td><strong>100.0</strong> (100.0, 100.0)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>57.7 (53.2, 62.2)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>40.6 (36.3, 45.1)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td><strong>100.0</strong> (100.0, 100.0)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>57.7 (53.2, 62.2)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>40.6 (36.3, 45.1)</td>
      <td>40.6 (36.3, 45.1)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen2-1.5B-Instruct<br>(Manual + ASR transcripts)</td>
      <td>Human</td>
      <td>89.1 (86.8, 91.4)</td>
      <td>91.4 (89.6, 93.3)</td>
      <td>90.3 (88.1, 92.4)</td>
      <td><strong>81.5</strong> (79.2, 83.8)</td>
      <td>92.6 (90.8, 94.4)</td>
      <td>86.7 (84.6, 88.8)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>84.9 (82.3, 87.4)</td>
      <td><strong>89.8</strong> (87.9, 91.7)</td>
      <td>87.3 (85.0, 89.5)</td>
      <td><strong>78.7</strong> (76.1, 81.2)</td>
      <td>91.5 (89.7, 93.2)</td>
      <td><strong>84.6</strong> (82.4, 86.8)</td>
    </tr>
    <tr>
      <td rowspan="2">Qwen3-1.7B-Base<br>(Manual + ASR transcripts)</td>
      <td>Human</td>
      <td>85.1 (82.0, 87.8)</td>
      <td>82.7 (79.9, 85.4)</td>
      <td>83.9 (81.0, 86.6)</td>
      <td>77.5 (74.6, 80.3)</td>
      <td>83.6 (81.0, 86.4)</td>
      <td>80.4 (77.6, 83.2)</td>
    </tr>
    <tr>
      <td>ASR</td>
      <td>72.7 (69.3, 76.2)</td>
      <td>86.6 (84.4, 88.9)</td>
      <td>79.0 (76.1, 82.1)</td>
      <td>67.0 (63.8, 70.4)</td>
      <td>87.7 (85.5, 90.0)</td>
      <td>76.0 (73.0, 79.0)</td>
    </tr>
  </tbody>
</table>
