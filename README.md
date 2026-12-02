# CISC 473 - Hate Speech and Offensive Language Detection

This folder contains the code and exported results for our final project.

## Main idea

We compare BERT and HateBERT on TweetEval-hate and then test weighted loss, oversampling, synonym augmentation, and a combined weighted-loss + synonym condition. We also run a synonym-perturbation robustness test and inspect common model errors.

## Main results

- BERT baseline Macro F1: 0.490 +/- 0.055
- HateBERT baseline Macro F1: 0.528 +/- 0.035
- Weighted loss: 0.511 +/- 0.047
- Oversampling: 0.485 +/- 0.006
- Synonym augmentation: 0.512 +/- 0.018
- Weighted loss + synonym augmentation: 0.506 +/- 0.022

The plain HateBERT baseline was the strongest model in our experiments.

## Reproducing the experiments

The reported runs were completed in Google Colab with a T4 GPU.

### Google Colab

1. Open `Code/Hate Speech Project.ipynb`.
2. Select a T4 GPU from Runtime > Change runtime type.
3. Run all cells.

### Command line

Install the dependencies and execute the notebook with:

```bash
pip install -r Code/requirements.txt
jupyter nbconvert --to notebook --execute "Code/Hate Speech Project.ipynb" --output "Hate Speech Project - Executed.ipynb"
```

TweetEval is downloaded programmatically. The notebook writes its output tables and figures to a results folder.

## Training settings

- Seeds: 42, 123, 999
- Epochs: 2
- Training batch size: 32
- Evaluation batch size: 64
- Learning rate: 2e-5
- Weight decay: 0.01
- Maximum sequence length: 96
