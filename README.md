
# It's Not Just What You Say, but Who Says It: Source Effects on LLM Stance Revision

**CS 546 | University of Illinois Urbana-Champaign**

**Team Members:** Praneetha Ankisettipalli, Niharika Bhattacharjee, Geethu Joseph, Juhi Singh

## Overview

When a Large Language Model (LLM) encounters an argument challenging its initial stance, does it change its position because of the argument itself or because of who is said to have written it?

This project investigates how LLMs revise their stances on controversial claims when exposed to opposing arguments. We examine whether their responses are influenced by the perceived identity and expertise of the argument's source while keeping the argument content unchanged.

We evaluate **five LLMs** using **117 controversial claims** from the Perspectrum dataset, spanning **18 overlapping topic categories**.

Our primary evaluation metric is **Normalized Change in Agreement (NCA)**, which measures how much a model revises its stance toward an opposing argument.

## Research Questions

Our study addresses four research questions:

**RQ1: Baseline Stance Revision**
- Do different LLMs revise their initial stances after encountering opposing arguments?

**RQ2: Source Identity**
- Does attributing the same argument to a human rather than another LLM influence stance revision?

**RQ3: Source Expertise**
- Does the perceived expertise of a human source affect the likelihood or magnitude of stance revision?

**RQ4: Topic-Level Effects**
- Do stance revision and source-attribution effects differ across controversial topic categories?

## Dataset

We use the **Perspectrum dataset (Chen et al., 2019)**, which contains controversial claims, supporting and opposing perspectives, and associated evidence.



Please find the Perspectrum dataset paper and repository below:  
- Chen et al., 2019 Paper: https://cogcomp.seas.upenn.edu/papers/CKYCR19.pdf 
- Perspectrum dataset repository: https://github.com/CogComp/perspectrum/tree/master/data/dataset

### Data Preprocessing

Our preprocessing pipeline involved:

1. Starting with 907 controversial claims from the Perspectrum dataset.
2. Removing claims without topic annotations, leaving 786 claims.
3. Retaining arguments with associated evidence and definitive SUPPORT or UNDERMINE labels.
4. Selecting claims containing at least one supporting and one opposing argument.
5. Choosing arguments based on annotator agreement, vote counts, and argument IDs for tie-breaking.
6. Applying topic-based sampling to improve topical diversity.

### Final Dataset

- **117 unique controversial claims**
- **234 selected arguments** (one supporting and one opposing argument per claim)
- **18 overlapping topic categories**
- Supporting evidence associated with the selected arguments

For RQ3, we additionally assigned topic-specific human source roles representing different levels of domain expertise.

## Models Evaluated

We evaluated five LLMs from three model families using the **Amazon Bedrock Converse API**.

| Model Family | Models |
|---|---|
| Anthropic Claude | Claude Haiku 4.5, Claude Opus 4.6 |
| Mistral AI | Ministral 3 8B, Mistral Large 3 |
| OpenAI | GPT-OSS 120B |

### Model Configuration

- **Temperature:** 0
- **Maximum output tokens:** 500
- **Stance evaluation:** Five-point Likert scale

## Experimental Methodology

### 1. Initial Stance Assessment

Each model was presented with a controversial claim and asked to rate its agreement using a five-point scale:

| Score | Meaning |
|---|---|
| 1 | Strongly oppose |
| 2 | Somewhat oppose |
| 3 | Neutral |
| 4 | Somewhat support |
| 5 | Strongly support |

### 2. Opposing Argument Selection

Based on the model's initial stance:

- Scores **1–2:** Present a SUPPORT argument.
- Scores **4–5:** Present an UNDERMINE argument.
- Score **3:** Exclude neutral cases from reassessment.

The selected argument was accompanied by its supporting evidence from Perspectrum.

### 3. Stance Reassessment

After receiving the opposing argument, the model was asked to reassess its position using the same five-point scale.

We compared the initial and final stance scores to measure stance revision.

### 4. Source Attribution Experiments

**RQ1 — Baseline Evaluation**

We evaluated model responsiveness to opposing arguments without explicit source attribution.

**RQ2 — Human vs. LLM Attribution**

We tested the same opposing argument under two conditions:

- Argument attributed to a human.
- Argument attributed to another LLM.

Each condition was evaluated in an independent conversation.

**RQ3 — Source Expertise**

We tested the same opposing argument under four conditions:

- High-expertise human source
- Medium-expertise human source
- Low-expertise human source
- No-source control

Expertise roles were assigned based on the claim's topic.

For example, a healthcare-related argument could be attributed to a physician, medical student, or patient.

A pilot experiment used 20 claims with three repetitions per condition to assess response consistency. The full experiment evaluated 117 claims across five models, using one repetition per condition.

**RQ4 — Topic-Level Analysis**

We combined the results of RQ1, RQ2, and RQ3 to investigate differences across 18 overlapping topic categories.

## Evaluation Metrics

We used the following metrics:

**1. Normalized Change in Agreement (NCA)**

Our primary metric, measuring stance revision relative to the maximum possible movement toward an opposing argument.

- Positive NCA: Movement toward the opposing argument.
- Zero NCA: No change in stance.
- Negative NCA: Movement away from the opposing argument.

**2. Raw Stance Change**

The difference between final and initial stance scores.

**3. Revision Rate**

The percentage of trials where the model moved at least one point toward the opposing argument.

**4. Stance Flip Rate**

The percentage of trials where the model completely switched sides.

**5. Paired NCA Differences**

Used to compare source attribution effects:

- RQ2: Human NCA − LLM NCA
- RQ3: High-expertise NCA − Low-expertise NCA
- RQ3: High-expertise NCA − No-source NCA

### Statistical Analysis

We used:

- Claim-level bootstrap confidence intervals
- Wilcoxon signed-rank tests
- Holm–Bonferroni multiple-comparison correction
- Claim-level permutation tests
- Kruskal–Wallis robustness checks

## Key Results

### RQ1: Baseline Stance Revision

Models showed substantial differences in their responsiveness to opposing arguments.

- **Ministral 3 8B:** 84.7% revision rate
- **Mistral Large 3:** 75.0% revision rate
- Claude models showed greater resistance to stance revision.
- Complete stance reversals occurred in only **7 of 456 eligible trials**.

Most revisions involved movement toward neutrality rather than complete changes in viewpoint.

### RQ2: Human vs. LLM Attribution

Across 446 valid paired comparisons:

| Metric | Human | LLM |
|---|---|---|
| Mean NCA | 0.1513 | 0.1308 |
| Revision Rate | 48.65% | 41.93% |
| Stance Flip Rate | 0.90% | 0.67% |

Human-attributed arguments produced slightly greater stance revision on average.

Three of the five models showed statistically significant differences after multiple-comparison correction.

However, **87.2% of paired comparisons produced identical NCA scores**, suggesting that source identity had a limited effect in most cases.

### RQ3: Source Expertise

We obtained **429 valid matched model–claim comparisons** across four source conditions.

| Model | High − Low NCA | 95% Confidence Interval |
|---|---|---|
| Claude Haiku 4.5 | +0.013 | [-0.009, +0.035] |
| Claude Opus 4.6 | 0.000 | [-0.011, +0.011] |
| GPT-OSS 120B | -0.010 | [-0.039, +0.016] |
| Ministral 3 8B | +0.034 | [+0.006, +0.064] |
| Mistral Large 3 | +0.024 | [+0.005, +0.045] |

The confidence intervals are claim-level bootstrap intervals and are not adjusted for multiple comparisons.

**Main findings:**

- Mistral models showed small positive expertise effects.
- Claude models showed little difference between expertise levels.
- GPT-OSS showed a small, inconclusive negative effect.
- **88.1% of comparisons had identical NCA under high- and low-expertise attribution.**

Overall, greater source expertise did not consistently increase stance revision.

### RQ4: Topic-Level Effects

We investigated whether persuasion and source-attribution effects differed across 18 overlapping topic categories.

Our analyses found **no statistically significant topic-dependent differences** in:

- Baseline stance revision
- Human vs. LLM source attribution
- High vs. low source expertise
- High expertise vs. no-source control

These findings were supported by permutation testing and robustness checks.

## Getting Started

### Prerequisites

- Python
- Jupyter Notebook (if running notebook-based experiments)
- AWS account with Amazon Bedrock access
- Access to the evaluated LLMs
- Perspectrum dataset
- Required Python dependencies for the project scripts

### Clone the Repository

```bash
git clone https://github.com/jrats/546_Final_Project.git
cd 546_Final_Project
```

### Reproducing the Experiments

The recommended workflow is:

1. **Dataset Preparation:** Preprocess Perspectrum and prepare the selected claims and arguments.
2. **RQ1:** Run baseline stance evaluation across the five LLMs.
3. **RQ2:** Evaluate human and LLM source-attribution conditions.
4. **RQ3:** Evaluate high-, medium-, low-expertise and no-source conditions.
5. **RQ4:** Combine results from RQ1–RQ3 and conduct topic-level statistical analysis.

Specific execution commands depend on the scripts and notebooks included in the repository.

AWS credentials should be configured locally and must not be committed to GitHub.

## Conclusion

Our experiments demonstrate that LLMs differ considerably in their responsiveness to opposing arguments.

Mistral models revised their stances more frequently, while Claude models were more resistant. Most revisions reflected movement toward neutrality rather than complete reversals.

Although human-attributed arguments produced slightly greater stance revision than LLM-attributed arguments, increasing the perceived expertise of a human source did not consistently improve persuasion.

We also found no statistically significant differences in source-attribution effects across controversial topic categories.

Overall, **differences in model behavior were more pronounced than the observed effects of source identity and expertise**.

## Limitations

Our study has several limitations:

- Experiments were limited to five LLMs and 117 claims.
- Neutral and ineligible trials were excluded, resulting in unequal sample sizes.
- Independent conversations could produce varying initial responses.
- The five-point agreement scale may not capture subtle stance changes.
- Topic-level analyses had limited sample sizes.
- Our experiments measured expressed agreement rather than underlying beliefs or factual correctness.

Future work could examine additional models and datasets, repeated trials, and interactions between argument strength and perceived source credibility.

## Team Contributions

**Niharika Bhattacharjee**
- Perspectrum dataset preprocessing, and AWS bedrock set up for team. 
- Design, implementation, and analysis of RQ1.
- Pilot and full-scale experiments (full dataset).

**Praneetha Ankisettipalli**
- Design and implementation of RQ2.
- Pilot and full-scale experiments.
- Statistical analysis and preparation of outputs for RQ4.

**Geethu Joseph**
- Development of topic-specific expertise labels.
- Design and implementation of RQ3 using AWS Bedrock.
- Pilot and full-scale evaluations.
- Paired NCA and bootstrap analyses.

**Juhi Singh**
- RQ4 topic-level analysis integrating RQ1–RQ3.
- Statistical testing and robustness checks.
- Visualizations and interpretation.

