# Context-Aware Weak Supervision for Low-Resource Hate Discourse Detection

Official implementation of the research paper:

**Context-Aware Weak Supervision for Low-Resource Hate Discourse Detection: A Transformer-Based Framework Applied to Islamophobia**

## Repository Contents

This repository provides the implementation of the proposed weak-supervision framework and the experimental evaluation of baseline and transformer-based models.

| File | Description |
|---|---|
| `Weak_Supervision_Data.ipynb` | Weak-label generation and preparation of the research dataset. |
| `Baseline_Models.ipynb` | Implementation and evaluation of baseline deep-learning models, including CNN and BiLSTM, together with associated testing procedures. |
| `Transformer_Models.ipynb` | Implementation and evaluation of transformer-based models, including HateBERT, RoBERTa, and BERTweet. |
| `requirements.txt` | Required Python dependencies. |

## Execution Order

The notebooks should be executed in the following order:

1. **Weak supervision:** Run `Weak_Supervision_Data.ipynb` to perform weak-label generation and prepare the weakly labeled dataset.
2. **Baseline experiments:** Run `Baseline_Models.ipynb` to train and evaluate the baseline models.
3. **Transformer experiments:** Run `Transformer_Models.ipynb` to train and evaluate the transformer-based models.

## Requirements and Environment

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

The experiments may require additional computational resources, particularly for transformer-based models. A GPU-enabled environment is recommended.

## Data Availability

The original social-media posts are not included in this repository. Their availability is subject to applicable platform policies and content-use conditions. The external datasets used in the study are available from their respective sources.

## Reproducibility

The notebooks document the main data preparation, model implementation, training, and evaluation procedures described in the associated research paper.

For further methodological and experimental details, please refer to the paper.

## Citation

If you use this implementation in your research, please cite the associated paper:

*Context-Aware Weak Supervision for Low-Resource Hate Discourse Detection: A Transformer-Based Framework Applied to Islamophobia.*

## Contact

For questions regarding the implementation, please contact the corresponding author.
