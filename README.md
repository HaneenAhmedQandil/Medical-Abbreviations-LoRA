# Medical abbreviations with LoRA

**A small language model, DeepSeek 1.5B, fine-tuned to understand medical abbreviations.**

![DeepSeek](https://img.shields.io/badge/DeepSeek-1.5B-4D6BFE)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers%20%2B%20PEFT-FFD21E?logo=huggingface&logoColor=black)

*Team project for the Natural Language Processing course, The British University in Egypt, February to March 2025*

> **About this repository:** it describes the project and holds no source code. The code is private and belongs to the team.

## The problem

Medical text is full of abbreviations, and many have more than one meaning. "AIS" can be *abbreviated injury scale* or *acute ischemic stroke*, depending on the sentence. General models often guess wrong, and retraining a whole model is expensive.

## What we did

- **Data:** 10,000 training examples sampled from [MeDAL](https://arxiv.org/abs/2012.13978), a public dataset of medical abbreviations in PubMed abstracts.
- **Method:** [LoRA](https://arxiv.org/abs/2106.09685), which freezes the model and trains small added matrices, so it needs far less memory than full fine-tuning.
- **Hardware:** an NVIDIA A100 GPU on a rented Google Cloud machine.

## Results

| Model | Average loss | Perplexity |
|---|---|---|
| DeepSeek 1.5B before | 8.73 | 6,179.7 |
| **DeepSeek 1.5B after LoRA** | **2.28** | **9.8** |

Lower is better for both. Perplexity shows how surprised a model is by the correct text, and it is calculated directly from the loss, so these are two views of one improvement.

We also compared the model's internal representation of an abbreviation with that of its full meaning. For "AIS" and *abbreviated injury scale*, the cosine similarity was 0.72. That is one example, not an average.

## Limits

- Loss and perplexity show a better fit to this kind of text. They don't show how often the model picks the right meaning, so accuracy is the next thing to measure.
- 10,000 examples are a small part of MeDAL, and rare abbreviations improved little or not at all.
- This is a course project and isn't meant for clinical use.

## Team

Built by a team of four, including Haneen Ahmed Qandil.

**Haneen's part:** worked on preparing the training data, fine-tuning the model with LoRA, and evaluating it before and after. Also did the literature review and prepared the IEEE-format paper.

## Contact

Haneen Ahmed Qandil: [haneenqandil.com](https://haneenqandil.com) · [LinkedIn](https://www.linkedin.com/in/haneen-ahmed-qandil-97a415232) · [GitHub](https://github.com/HaneenAhmedQandil)
