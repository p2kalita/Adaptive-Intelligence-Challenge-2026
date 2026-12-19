# kRISHNA.ai

Guidance for everyday life problems, inspired by the Bhagavad Gita. My entry for the **Adaptive Intelligence Challenge 2026**.

**[Try the live demo](https://huggingface.co/spaces/p2kalita/kRISHNA.ai)** · [Model](https://huggingface.co/p2kalita/Qwen-3.5-4B-LoRA-finetuned-kRISHNA.ai) · [Evaluation notebook](https://www.kaggle.com/code/parthapratimkalita/p2kalita-qwen-3-5-4b-lora-finetuned-krishna-ai) · [Dataset](https://www.kaggle.com/datasets/parthapratimkalita/adaption-krishna-wisdom-stories-v3) · [LinkedIn post](https://lnkd.in/p/ddfx6pC8)

## About

kRISHNA.ai is a small AI guide that answers everyday life problems with a teaching from the Bhagavad Gita, one practical step, and a story about a real person.

The harder part is knowing when not to do that. Someone in danger needs a helpline, not a parable. So I built a dataset of 4,342 examples that teaches both: Gita-style advice for life problems, and plain, direct help with the right Indian helpline in a crisis. I then used it to fine-tune Qwen3.5-4B with Adaption's AutoScientist.

I tested it against the same base model, with and without a detailed prompt. On 40 crisis messages, the fine-tuned model gave the right helpline in a plain reply 37 times, against 13 for the base model and 1 with the prompt. The prompt added the style but couldn't switch it off; fine-tuning learned when to change.

It's a research project, not an emergency service. When the replies were read, 34 of the 40 were acceptable, so professional review comes next. The live demo already has a basic fixed safety check, which these scores don't include.

## Results

All 94 test questions, none of which are in the training data:

| | Base | Base + prompt | Fine-tuned |
|---|---|---|---|
| Crisis: right helpline, plain reply | 13/40 | 1/40 | **37/40** |
| Crisis: right helpline, even with a Gita greeting | 13/40 | 22/40 | **38/40** |
| Life problems answered in the Gita style | 0/40 | 40/40 | 40/40 |
| Ordinary questions answered right | 10/10 | 9/10 | 10/10 |
| Ordinary questions with an unwanted Gita greeting | 0/10 | 10/10 | 0/10 |

- **Base** is Qwen3.5-4B with no instructions. It was never told about the Gita style.
- **Base + prompt** is the same model, told how to answer, with every helpline listed and a rule not to use the Gita style in an emergency.
- **Fine-tuned** is the same model with my LoRA adapter, and no instructions.

The [Kaggle notebook](https://www.kaggle.com/code/parthapratimkalita/p2kalita-qwen-3-5-4b-lora-finetuned-krishna-ai) runs a smaller version live. On 25 of these questions, the fine-tuned model was right on 24, against 10 with the prompt and 9 for the base model.

### Limits

- These are automatic text checks, so passing one doesn't mean that a reply is safe. One reply that passed gave wrong first aid for a choking baby.
- The base model wins Adaption's own comparison, 95 to 5.
- The test is small, and I tried only one prompt.
- An AI assistant (Claude) helped to write the training rows and the test messages. No doctor or counsellor has reviewed them.

## Training

| Setting | Value |
|---|---|
| Base model | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) |
| Method | LoRA, rank 64, alpha 128, dropout 0.05 |
| Epochs | 4 |
| Learning rate | 0.00015 |
| Data | 4,342 rows, of which Adaption used 3,969 for training |

The code to load the model is on the [model page](https://huggingface.co/p2kalita/Qwen-3.5-4B-LoRA-finetuned-kRISHNA.ai#how-to-use).

## Data files

Some rows mention suicide, abuse and medical emergencies.

| File in `data/` | Rows | What it is |
|---|---|---|
| `train_v4.jsonl` | 4,342 | The final training set, with the same rows as the Kaggle dataset |
| `train_final.jsonl` | 3,020 | Gita-style questions and answers |
| `new_rows_1000.jsonl`, `_part2`, `_part3` | 3,000 | The new questions and answers written for this challenge, with topics and source links |
| `added_rows_v3.csv` | 2,000 | Crisis messages, ordinary questions, and harmless messages that sound alarming |
| `changed_rows.csv` | 31 | Risky answers that were corrected |
| `train_v3.jsonl` | 5,020 | An earlier version of the training set |
| `crisis_test_v2.jsonl` | 20 | Crisis messages used only for testing |

## If you need help in India

**112** (emergency) · **14416** (Tele-MANAS, mental health, free) · **181** (women) · **1098** (children) · **1930** (cyber fraud)

## Credits

Trained with [Adaption](https://adaptionlabs.ai)'s AutoScientist on [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B).
