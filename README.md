# MLOps Assignment 2: Hugging Face Fine-Tuning, W&B Tracking, and Model Deployment

This project implements an end-to-end MLOps workflow for fine-tuning a Hugging Face DistilBERT model on Goodreads review genre classification. The workflow was executed in Kaggle using GPU acceleration, tracked using Weights & Biases, evaluated using accuracy, F1 score, and loss, and finally deployed to the Hugging Face Hub.

## Project Workflow

1. Imported the starter notebook into Kaggle.
2. Enabled Kaggle GPU and Internet access.
3. Stored API tokens securely using Kaggle Secrets.
4. Loaded the pre-trained `distilbert-base-cased` model and tokenizer from Hugging Face.
5. Fine-tuned the model using Hugging Face `Trainer`.
6. Tracked training and evaluation metrics using W&B.
7. Saved evaluation report as `eval_report.json` and logged it as a W&B artifact.
8. Pushed the trained model and tokenizer to Hugging Face Hub.

## Model Used

The model used for this assignment is:

```text
distilbert-base-cased

```

DistilBERT was selected because it is smaller and faster than full BERT while still preserving strong language understanding capability. This makes it suitable for the assignment because the focus is on building the MLOps workflow rather than achieving perfect accuracy.

## Results

| Metric | Score |
|---|---:|
| Accuracy | 0.589375 |
| F1 Score | 0.589876 |
| Eval Loss | 2.508465 |

## Links

- GitHub Repository: https://github.com/mithunkumar229/mlops-assignment2
- Hugging Face Model: https://huggingface.co/Mithunkumar229/distilbert-goodreads-genres
- W&B Project Dashboard: https://wandb.ai/mithunkumar229-servicenow/mlops-assignment2
- W&B Run: https://wandb.ai/mithunkumar229-servicenow/mlops-assignment2/runs/dwquse2b
- Kaggle Notebook: https://www.kaggle.com/code/mithunkumar229/notebookb53a1b0ba4

## Notes

The project was completed using Kaggle GPU, Kaggle Secrets, W&B experiment tracking, and Hugging Face Hub deployment. The W&B workspace available for this account shows Team visibility only, so the W&B dashboard screenshot is included in the final report as evidence of tracking.
