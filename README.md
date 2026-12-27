# Hindi Speech-to-Text Fine-Tuning Using Whisper

Fine-tuning OpenAI Whisper Small for Hindi speech recognition using the Google FLEURS Hindi dataset and LoRA (Low-Rank Adaptation).

## Project Links

- **Kaggle Notebook:** [View Notebook](https://www.kaggle.com/code/aryanmukundsingh/hindi-speech-to-text-fine-tuning)
- **Research Report:** [View Research Report](Research_Report.pdf)

## Overview

The objective of this project was to improve Hindi speech recognition by fine-tuning the pre-trained Whisper Small model on Hindi audio data.

I used parameter-efficient fine-tuning with LoRA to train a small portion of the model's parameters, reducing training requirements while adapting the model to Hindi speech.

## Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- OpenAI Whisper Small
- PEFT (LoRA)
- JiWER
- Kaggle GPU (Tesla T4)

## Dataset

**Google FLEURS – Hindi (`hi_in`)**

| Split      | Samples |
| ---------- | ------: |
| Training   |   2,120 |
| Validation |     239 |
| Test       |     418 |

The test split was kept separate from training and checkpoint selection and used for final evaluation.

## Fine-Tuning Configuration

- Base model: `openai/whisper-small`
- Method: LoRA
- LoRA rank: 16
- LoRA alpha: 32
- Trainable parameters: approximately 0.73%
- Training: 4 epochs across two rounds
- Precision: FP16

## Results

Evaluated the original and fine-tuned models on the held-out FLEURS Hindi test set.

| Metric | Original Whisper | Fine-Tuned Whisper |
| ------ | ---------------: | -----------------: |
| WER    |           66.04% |         **42.81%** |
| CER    |           33.60% |         **16.96%** |

- **WER relative error reduction:** 35.18%
- **CER relative error reduction:** 49.52%

Lower WER and CER indicate better transcription quality.

## Personal Audio Testing

I also compared both models on six personal Hindi audio recordings. One recording showed improvement, while the other five showed no change.

These recordings were supplementary tests and are not part of the FLEURS benchmark results.

## Limitations and Future Improvements

- Improve recognition of Hindi-English code-switching.
- Evaluate on more speakers and diverse recording conditions.
- Explore additional Hindi training data.
- Investigate decoding and preprocessing improvements.

## Author

**Aryan Mukund Singh**

- [GitHub](https://github.com/Aryan-040)
- [LinkedIn](https://www.linkedin.com/in/aryan-mukund-singh/)
- [Portfolio](https://aryan-dev-mu.vercel.app/)
