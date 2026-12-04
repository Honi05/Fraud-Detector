# Fraud Detection System

A multi-agent pipeline that flags fraudulent financial transactions. It combines transaction data, user behaviour, location data and the text of SMS and email messages. Built for the Reply Mirror Challenge, where the team **ranked 2nd globally among university teams**.

The system mixes three kinds of evidence:

- **Unsupervised anomaly detection** (Isolation Forest) on engineered transaction features
- **Rule-based risk heuristics** that encode known fraud patterns
- **LLM-based text analysis** that scores phishing and social-engineering risk in a user's messages

> **Dataset:** the challenge data is hosted on Hugging Face and is not included in this repository:
> [honi05/FraudDetector](https://huggingface.co/datasets/honi05/FraudDetector)

## Architecture

```
            transactions.csv, users.json, locations.json, sms.json, mails.json
                                         │
                                         ▼
                                     DataAgent        load and clean all sources
                                         │
                 ┌───────────────────────┴───────────────────────┐
                 ▼                                               ▼
           FeatureAgent  ◄──────── TextAgent (LLM)          ProfileAgent
     amounts, time, IBAN country,   phishing risk of     rolling per-user baseline
     location, transaction type     user's SMS/emails    (no look-ahead)
                 └───────────────────────┬───────────────────────┘
                                         ▼
                                     RiskAgent         Isolation Forest + heuristics
                                         │             (+ gradient boosting when labels exist)
                                         ▼
                                   DecisionAgent       adaptive threshold
                                         │
                                         ▼
                              output/predictions.txt
```

| Agent | Responsibility |
| --- | --- |
| `DataAgent` | Loads and cleans transactions, user profiles, GPS traces, SMS and email threads |
| `FeatureAgent` | Builds transaction features: amount and log-amount, balance, hour and weekday, transaction and payment type, sender/recipient IBAN country mismatch, distance from the user's last known location |
| `TextAgent` | Collects the messages that mention each user and asks an LLM for a 0–1 fraud-risk score, cached per user |
| `ProfileAgent` | Keeps a rolling history per sender: amount z-score, time since last transaction, 1h/24h transaction counts, new recipient, new payment method, night activity. Only past transactions are used, so there is no look-ahead leakage |
| `RiskAgent` | Standardises features, fits an Isolation Forest (200 trees), and combines the anomaly score with rule-based heuristics and, if labels are available, a gradient boosting classifier into one 0–1 score |
| `DecisionAgent` | Blends a fixed base threshold with a quantile threshold derived from a target flag rate, with safeguards against flagging nothing or everything |

## Design decisions

- **Robust to an unreliable LLM:** the model runs at temperature 0 and must return a single number. Any API or parsing failure falls back to a neutral score, so one bad response never stops the pipeline.
- **No data leakage:** behavioural features are computed in time order from each user's past transactions only.
- **Controlled output size:** the challenge penalises both missed fraud and over-flagging. The adaptive threshold keeps the share of flagged transactions near a configurable target (15% by default).
- **Cost control:** LLM scores are cached per user, so each user's messages are analysed once rather than once per transaction.

## Getting started

**Requirements:** Python 3.10+ and an [OpenRouter](https://openrouter.ai) API key.

```bash
git clone https://github.com/Honi05/Fraud-Detector.git
cd Fraud-Detector
pip install -r requirements.txt
export OPENROUTER_API_KEY="sk-or-v1-..."     # Windows PowerShell: $env:OPENROUTER_API_KEY="..."
```

Download the dataset from Hugging Face into `./data`, then run:

```bash
python main.py --data ./data --output ./output/predictions.txt
```

### Options

| Argument | Default | Description |
| --- | --- | --- |
| `--data` | (required) | Directory containing the input files |
| `--output` | `./output/predictions.txt` | Path of the predictions file |
| `--threshold` | `0.45` | Base risk threshold |
| `--flag-rate` | `0.15` | Target share of transactions to flag |

### Input data

| File | Required | Content |
| --- | --- | --- |
| `transactions.csv` | Yes | Transactions with sender/recipient IDs and IBANs, amount, balance, type, payment method, timestamp |
| `users.json` | Recommended | User profiles (name, IBAN, city) |
| `locations.json` | Recommended | GPS traces per user |
| `sms.json`, `mails.json` | Recommended | Message threads used for text risk scoring |

### Output

`output/predictions.txt` contains one flagged transaction ID per line:

```
TX000123
TX000456
```

## Additional tools

**Supervised model (`train_model.py`):** builds weak labels from rules (very large amounts, chargebacks and reversals, users with many suspicious messages), adds LLM text-risk features, and trains a Random Forest saved to `models/`.

**LLM observability (`trace_langfuse.py`):** sends traced LLM calls to [Langfuse](https://langfuse.com) under a unique session ID, as required for challenge submission. It needs extra packages and Langfuse keys (see `.env.example`):

```bash
pip install langfuse langchain-openai ulid-py
python trace_langfuse.py
```

## Project structure

```
agents/             Pipeline agents (data, feature, text, profile, risk, decision)
utils/              LLM client and output helpers
main.py             Pipeline entry point
train_model.py      Weakly supervised model training
trace_langfuse.py   Langfuse tracing for LLM calls
requirements.txt    Core dependencies
```

## Tech stack

Python · pandas · NumPy · scikit-learn (Isolation Forest, Gradient Boosting, Random Forest) · OpenRouter (GPT-4.1-mini) · Langfuse

## Team

**Masala Techii:** Honi Arora, Owais Mehboob, Sanya Khan
