# Investigating Scientific Visual Reasoning in IBM Granite Vision

**Independent Research Project | December 2026**

Amelia Bolla — MEng Materials Science, University of Oxford

## Overview

This project investigates the scientific visual reasoning capabilities of IBM Granite Vision 3.2 2B using electronic band structure diagrams as a controlled experimental testbed.

The investigation explores the effects of prompt engineering, answer ordering and scientific domain knowledge on multimodal classification performance.

## Key Findings

- 100% of predictions across 33 controlled classification evaluations favoured direct band gaps.
- Classification accuracy remained at 33.3% across the three balanced pilot images.
- Changing the ordering of classification options did not alter predictions.
- Four text-only knowledge assessments revealed substantive misconceptions about electronic band theory.
- Providing correct scientific definitions did not improve image-based classification performance on the pilot images.

These findings identify limitations in domain-specific scientific interpretation and motivate further investigation into the reliability of multimodal AI systems.

## Research Questions

1. Can Granite Vision accurately classify electronic band structures?
2. Do different prompting strategies influence scientific classification behaviour?
3. Is the observed classification preference attributable to answer-position bias?
4. Do deficiencies in scientific domain knowledge contribute to incorrect classifications?
5. Can knowledge-grounded prompting improve scientific interpretation?

## Dataset

A balanced dataset of 30 synthetic electronic band structures was generated using NumPy and Matplotlib:

- 10 direct band gap structures
- 10 indirect band gap structures
- 10 overlapping band structures

Ground-truth classifications and signed energy gaps were derived analytically from the graph-generation equations.

Three representative images were selected for the controlled pilot experiments.

## Methodology

IBM Granite Vision 3.2 2B was implemented using Hugging Face Transformers and PyTorch in Google Colab.

The experimental investigation comprised:

1. Preliminary baseline and structured prompting.
2. Literature-informed prompting strategies, including structured formatting, image analysis and bias awareness.
3. Answer-ordering controls using all six permutations of the classification options.
4. Text-only scientific domain knowledge assessment.
5. Knowledge-grounded prompting using explicit physical classification rules.

## Results

| Experiment | Evaluations | Direct predictions | Accuracy |
|---|---:|---:|---:|
| Literature-informed prompting | 12 | 12 | 33.3% |
| Answer-ordering control | 18 | 18 | 33.3% |
| Knowledge-grounded prompting | 3 | 3 | 33.3% |
| Combined | 33 | 33 | 33.3% |

The persistent preference for direct classification remained unchanged across the tested prompting strategies and answer orderings.

Text-only assessments additionally revealed misconceptions including:

- Confusion between energy equality and wavevector alignment.
- Incorrect association of direct band gaps with zero energy separation.
- Incorrect definitions of indirect band gaps.
- Failure to recognise overlapping electronic bands.

### Classification Accuracy

![Classification accuracy](Figures/classification_accuracy.png)

*Figure 1. Classification accuracy across six experimental conditions. All conditions achieved 33.3% accuracy, equivalent to the expected accuracy of uniform random guessing on a balanced three-class dataset.*

### Classification Preference

![Classification preference](Figures/classification_preference.png)

*Figure 2. Distribution of ground-truth classifications and model predictions across 33 evaluations of three distinct pilot images. Granite consistently predicted direct band gaps despite the balanced ground-truth distribution.*

The observed classification preference persisted across different prompting strategies, answer-order permutations and knowledge-grounded prompting. These results suggest that the preference cannot be explained solely by answer-position bias.

## Discussion

The results provide preliminary evidence of a classification-specific preference that cannot be explained solely by answer-position bias.

Scientific inaccuracies in text-only responses demonstrate that visual interpretation errors are not the only limitation observed.

Furthermore, supplying correct physical definitions did not resolve the classification preference.

The experiments do not establish the underlying model mechanism, but suggest that scientific domain knowledge, visual information extraction and the application of physical rules warrant further investigation.

## Proposed Improvements

Future research could investigate:

- Explicit numerical extraction of band extrema.
- Hybrid AI–Python workflows separating visual extraction from deterministic physical classification.
- Domain-specific fine-tuning using labelled scientific diagrams.
- Uncertainty-aware classification to reduce unsupported predictions.
- Comparison with newer Granite Vision models.
- Extension to realistic DFT-generated electronic band structures.

## Repository Structure

- `Datasets/` — Synthetic band structures and ground-truth data.
- `Notebooks/` — Dataset generation, model implementation and experimental code.
- `Results/` — Recorded model responses and experimental results.
- `Documentation/` — Research log, prompt design and methodological decisions.
- `Figures/` — Visual summaries of experimental findings.

## Limitations

Although 30 synthetic band structures were generated, the reported controlled classification experiments used three distinct pilot images.

The 33 evaluations therefore represent repeated testing under different prompting conditions rather than 33 independent scientific samples.

The investigation is exploratory, uses a single model version and does not establish general performance across scientific visualisations.

## Technologies

Python · NumPy · pandas · Matplotlib · PyTorch · Hugging Face Transformers · IBM Granite Vision

## References and Acknowledgements

- IBM Granite Vision 3.2 2B: https://huggingface.co/ibm-granite/granite-vision-3.2-2b
- Hugging Face Transformers: https://huggingface.co/docs/transformers
- Ismithdeen, M. I., Khattak, M. U., & Khan, S. (2025). Promptception: How sensitive are large multimodal models to prompts? In Findings of the Association for     Computational Linguistics: EMNLP 2025 (pp. 23950–23985). Association for Computational Linguistics. https://doi.org/10.18653/v1/2025.findings-emnlp.1302

The model implementation was adapted from IBM's official documentation. AI-assisted coding was used during development and debugging.
