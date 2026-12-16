# MedGemma & TxGemma Notebooks

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Transformers-FF6F00)
![License](https://img.shields.io/badge/license-MIT-green)

Hands-on experiments with Google's health-focused open models:
**MedGemma** (medical text and image understanding) and **TxGemma** (therapeutics and drug-discovery reasoning).

## Notebooks

| Notebook | What it does | Hardware |
| --- | --- | --- |
| [`fine_tune_MedGemma_with_hugging_face.ipynb`](notebooks/fine_tune_MedGemma_with_hugging_face.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DestinBir/MedGemma/blob/main/notebooks/fine_tune_MedGemma_with_hugging_face.ipynb) | Fine-tunes MedGemma on a medical imaging task with Hugging Face TRL + LoRA and pushes the result to the Hub | GPU with bfloat16 and ≥ 40 GB (e.g. A100) |
| [`[TxGemma]Quickstart_with_Hugging_Face.ipynb`](notebooks/%5BTxGemma%5DQuickstart_with_Hugging_Face.ipynb) | Loads TxGemma from the Hub and runs therapeutic property prediction prompts | T4 for 2B/9B, larger GPU for 27B |

## Getting started

1. Request access to the models on Hugging Face:
   [MedGemma](https://huggingface.co/google/medgemma-4b-it) ·
   [TxGemma](https://huggingface.co/google/txgemma-2b-predict)
2. Create a Hugging Face access token (`read` for inference, `write` to push fine-tuned weights).
3. Open a notebook in Google Colab, add the token as the `HF_TOKEN` secret, pick a GPU runtime and run all cells.

To run locally instead:

```bash
pip install -U transformers accelerate peft trl datasets bitsandbytes
huggingface-cli login
jupyter notebook notebooks/
```

## Disclaimer

These notebooks are for research and education only. Model outputs are **not** medical advice and must not be used for clinical decisions.

## Credits

The notebooks are adapted from Google's official Health AI Developer Foundations tutorials (Apache 2.0).

## License

Repository content is released under the [MIT License](LICENSE); the original Google notebook code remains under Apache 2.0.
