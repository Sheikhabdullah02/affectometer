# Affectometer: emotion recognition with Llama 3

Can a language model tell what someone is feeling? This study tests two Llama 3 models on TV dialogue, Reddit comments and short texts in five languages.

![Accuracy by dataset, model and prompt](accuracy.png)

## What I found

**It depends on the text more than the model.** The models were right 62% of the time at best on TV dialogue, but never more than 30% of the time across five languages.

- **A bigger model isn't always better.** The best balanced score (macro F1 of 0.515) came from the smaller 8B model on TV dialogue.
- **Examples in the prompt help sometimes.** They improved the balanced score in 5 of 6 cases, but accuracy fell in three.
- **Feelings people don't name are hard.** About a third of the 420 mistakes were labelled as implied emotion.

All scores are in [`results.csv`](results.csv).

## Run it

You need a free [Groq](https://console.groq.com) API key. The notebooks ask for it and don't store it.

```bash
pip install -r requirements.txt
```

Run the notebooks in order. They were written for Google Colab.

| Notebook | What it does |
|---|---|
| `1_sample_datasets` | Takes a fixed random sample from each dataset |
| `2_ask_models` | Asks both models, with and without examples |
| `3_score` | Calculates accuracy and macro F1 |
| `4_explain_errors` | Sorts the mistakes into types |
| `5_test_better_prompts` | Tries prompts written for each type of mistake |

## Limits

There were only 50 to 60 texts for each result, so small differences may be chance. A language model sorted the mistakes, and a third of them fitted no category. Better prompts were tested fully on the 8B model only, because the free daily limit ran out.

The datasets are GoEmotions, MELD and CULEMO.
