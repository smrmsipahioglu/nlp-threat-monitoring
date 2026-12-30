# Toxic Comment Detection with LSTM

Classifies English online comments as toxic or non-toxic with an LSTM network, and explores their sentiment with VADER. A second notebook turns the predictions into a simulated security (SIEM-style) threat report.

MSc course project, Computer Engineering, Istanbul Medipol University.

> The notebook output contains offensive words taken from the dataset.

## Data

A small subset (1,465 comments: 753 toxic, 712 non-toxic) of the public Jigsaw Toxic Comment Classification dataset, made of Wikipedia talk-page comments. The files are not included; see [`data/README.md`](data/README.md).

## Method

1. **Cleaning:** lowercase, remove punctuation and digits
2. **Class weighting:** toxic rows are repeated three times
3. **Tokenizing:** Keras `Tokenizer`, sequences of 50 words
4. **Model:** embedding (32) → LSTM (32) → dense (512) → sigmoid, with dropout and L2
5. **Training:** 15 epochs, batch size 32, Adam
6. **Prediction:** a comment is labelled toxic at a score of 0.9 or higher
7. **Sentiment:** VADER labels each comment positive, negative or neutral, separately from the classifier

## Simulated threat report

`siem_threat_report.ipynb` reads the scores that the first notebook saves in `pred_test.csv` and assigns each of the 57 test comments a level:

| Score | Level | Comments |
|---|---|---|
| 0–30 | Low Suspicion | 27 |
| 30–50 | Suspicious | 10 |
| 50–70 | High Threat | 2 |
| Above 70 | Severe Attack | 18 |

Comments scoring above 50 are counted as threats (20 of 57). Isolation Forest separately marks unusual scores as statistical outliers. The notebook draws charts and writes an Excel report. This is a proof of concept: there is no network traffic, log data or connection to a real IDS or SIEM product. The saved output comes from a separate training run, so the counts change when the model is retrained.

## Results

Saved notebook run, on a sample of 297 rows:

| Class | Precision | Recall | F1 |
|---|---|---|---|
| Non-toxic | 0.78 | 0.69 | 0.73 |
| Toxic | 0.93 | 0.95 | 0.94 |

Accuracy 0.90. No random seed is fixed for training, so results change between runs; accuracy ranged from 0.68 to 0.96 across four runs.

**These scores do not measure performance on unseen comments.** The evaluation sample is drawn from the full dataset after toxic rows are repeated, so most of it was also used for training. Accuracy on new comments is expected to be clearly lower.

### Limits of the threat report

- The levels only reflect the toxicity score, so the model's mistakes carry over. In the saved run, a polite apology is labelled "Severe Attack", while a comment calling someone a "fool" and a "cancer" is labelled "Low Suspicion".
- Isolation Forest finds unusual scores, both low and high. An outlier is not necessarily a threat, so it is reported in its own column.
- The levels use fixed limits that were not tuned on labelled security data.

## How to run

Tested with Python 3.13, TensorFlow 2.22 and pandas 3.0.

```bash
pip install -r requirements.txt jupyter
jupyter notebook
```

Run `toxic_comment_detection.ipynb` first, then `siem_threat_report.ipynb`. `toxic_comment_detection.py` contains the first notebook's code as a plain script.

## Next steps

- Remove duplicates and split the data before repeating toxic rows
- Evaluate only on a held-out test set
- Compare with a TF-IDF + logistic regression baseline and a BERT model
- Train on the full Jigsaw dataset
- Tune the threat levels on labelled examples
