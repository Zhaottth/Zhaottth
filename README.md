![Terry Zhao — AI graduate student at Hawaiʻi Pacific University](./assets/header.svg)

I’m pursuing a master’s in artificial intelligence at Hawaiʻi Pacific University. I study how neural networks learn and build AI agents that can keep working while we chat.

## What I’m building

### [HiSuda](https://github.com/Zhaottth/HiSuda) · AI agents in Go

How do you keep a conversation responsive while an agent works on a long task? In HiSuda, I’m exploring how to separate chat from background work, save conversation history, and recover interrupted tasks.

[Explore the project](https://github.com/Zhaottth/HiSuda#readme) · [Browse the CLI](https://github.com/Zhaottth/HiSuda/tree/codex/v2-07/cmd/hisuda)

## Research notebook

### [Fixed Gain versus Dynamic Gating in Small Byte-Level Language Models](https://github.com/Zhaottth/deeplearningSTU/blob/main/papers/activation-gain/README.en.md)

*Working paper · Not peer reviewed*

Does a model benefit from remembering how active a neuron has been, or can simply doubling the signal work just as well?

I compared five approaches across **45 training runs** on one Chinese lyrics dataset. With five seconds of training, doubling the signal improved mean next-byte accuracy over the baseline by **6.31 percentage points for LSTM** and **2.40 for GRU**. The Transformer had its highest mean accuracy with squaring. These short runs leave open what happens after longer training.

[English paper](https://github.com/Zhaottth/deeplearningSTU/blob/main/papers/activation-gain/README.en.md) · [Chinese paper](https://github.com/Zhaottth/deeplearningSTU/blob/main/papers/activation-gain/README.md) · [PyTorch code](https://github.com/Zhaottth/deeplearningSTU/blob/main/papers/activation-gain/train.py) · [Results (CSV)](https://github.com/Zhaottth/deeplearningSTU/blob/main/papers/activation-gain/main.csv)

## What I’m learning

My [study roadmap](https://github.com/Zhaottth/deeplearningSTU#readme) starts with SQL and data processing and leads into deep learning. Right now, I’m focusing on how gradients flow through a network in PyTorch and how attention works inside a Transformer.

If you’ve tried a similar experiment or have ideas for a better baseline, I’d love to hear from you. [Email me at tzhao3@my.hpu.edu](mailto:tzhao3@my.hpu.edu).
