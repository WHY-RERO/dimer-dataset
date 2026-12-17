<div align="center">

# 📚 Dimer Group Turkish Q&A Dataset

### Fine-Tuning Data for a Corporate Language Model

A **Turkish, sourced and audited** question–answer dataset about Dimer Group and its companies
(Dimer Mermer, Dimin Madencilik, D Mineral, Difer Enerji, Dirisa İnşaat). Built to fine-tune and evaluate a corporate language model.

![Language](https://img.shields.io/badge/language-Turkish-E30A17?style=for-the-badge)
![Format](https://img.shields.io/badge/format-JSONL-0A66C2?style=for-the-badge)
![Examples](https://img.shields.io/badge/examples-30,889-2EA44F?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/🤗_datasets-compatible-FFD21E?style=for-the-badge)

</div>

---

## 📊 Statistics

| Split | Examples |
|---|---:|
| 🏋️ Train | 28,635 |
| 🧪 Validation | 1,597 |
| 🎯 Test: Dimer Mermer | 520 |
| 🎯 Test: group companies | 137 |

## 📁 Folders

| Folder | Contents |
|---|---|
| `egitim/` | Training files |
| `dogrulama/` | Validation during training; do not mix into training data |
| `test/` | Final post-training evaluation; questions and near-duplicates are absent from training data |
| `kaynak_bilgileri/` | Verified facts and source links that the examples are based on |

### Test Sets

- `test_seti.jsonl`: Dimer Mermer (520 questions)
- `test_seti_grup.jsonl`: Dimin Madencilik, D Mineral, Difer Enerji, Dirisa İnşaat and Dimer Group (137 questions)

Each question includes the `beklenen` (expected) answer, `beklenen_sayilar` (numbers that must appear in the answer) and source `bilgi_idleri` (fact IDs). The group test set contains two special question types:

- **`bilinmeyen`** (unknown): The model must not fabricate and should redirect to the company's official channel.
- **`celiskili`** (conflicting): Sources disagree, so the model must not give a definitive value.

## 🧾 Formats

The same data is provided in four formats. Pick **one format** that matches your training tool:

| File | Structure | Suitable tools |
|---|---|---|
| `chat_*.jsonl` ⭐ | `{"messages":[{"role":"system"},{"role":"user"},{"role":"assistant"}]}` | Unsloth, Hugging Face TRL, Axolotl, OpenAI fine-tuning (**recommended**) |
| `sharegpt_*.jsonl` | `{"system","conversations":[{"from":"human"},{"from":"gpt"}]}` | LLaMA-Factory and ShareGPT-style tools |
| `instruction_*.jsonl` | `{"instruction","input","output","system"}` (Alpaca) | Alpaca-style tools (multi-turn chats excluded: 27,555 / 1,559) |
| `kayitlar_*.jsonl` | Messages + company, question type, source URL, confidence | Analysis and filtering; not for direct training |

## 🚀 Quick Start

```python
from datasets import load_dataset

ds = load_dataset("json", data_files={
    "train": "egitim/chat_train.jsonl",
    "validation": "dogrulama/chat_val.jsonl",
})
```

## 💡 Training Notes

- Every example uses the same system prompt; use the same system prompt at inference time.
- Compute loss only on assistant responses (the system prompt is ~66% of tokens).
- 1–2 epochs are usually sufficient.
- Where sources conflict (founding year, number of export countries, etc.), answers give a range or explicitly state the conflict. See `kaynak_bilgileri/dimer_mermer_celiskiler.json`.
- Time-dependent facts (such as management changes) are given chronologically.

> [!NOTE]
> The dataset is compiled from the companies' publicly available sources. Official channels should be considered authoritative for up-to-date company information.

## 📄 License

All rights reserved. This repository is published for viewing and portfolio purposes only. See [LICENSE](LICENSE) for details.

---

<div align="center">

**RERO** · Diyarbakır, Türkiye

[![GitHub](https://img.shields.io/badge/GitHub-WHY--RERO-181717?style=flat-square&logo=github)](https://github.com/WHY-RERO)
[![Web](https://img.shields.io/badge/Web-why--reronuzzz.com-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://why-reronuzzz.com)

</div>
