---
title: "Alibaba releases the first open Qwen4 model: 1 million tokens on a laptop"
excerpt: "Qwen4-35B-A3B uses only 3 billion parameters at each step; the model understands images and video and can run on a laptop with 24 GB of memory."
hook: "Big model, small computer"
fact: "3 billion"
factLabel: "Parameters active per token"
category: "News"
---
On December 4, Alibaba released Qwen4-35B-A3B, the first open-weight model in the Qwen4 family, on Hugging Face and ModelScope. The model comes under the Apache 2.0 license, which means it can be used free of charge, including for commercial purposes. The Qwen4 family was introduced in mid-November with the closed Qwen4-Max.

## Few parameters, long memory

The model uses a "mixture of experts" (MoE) architecture: it has about 35 billion parameters, but only around 3 billion of them are active for each token. At each step, 8 of 256 experts plus one shared expert are switched on. The context window reaches up to 1 million tokens, which means it can read long documents or videos in one go. Besides text, it directly understands image and video input.

The architecture is hybrid: some layers compress the history into a fixed-size memory, while sparse attention layers preserve detail. An extra component that predicts several tokens ahead also speeds up responses.

## On an ordinary laptop

According to VentureBeat, the compressed versions need roughly 18 to 25 GB of memory, which means they fit on a laptop with 24 GB of memory. The model scores 25 on the independent Artificial Analysis index, about 5 points ahead of open models of similar size, but well behind the best closed models. It has weak spots too: it produces very long answers and scores low on knowledge recall tests.

## Why it matters

Running powerful AI models usually requires expensive cloud servers. Models like Qwen4-35B-A3B open up local use, where data never leaves the computer, to everyone, and they increase pressure on prices. We told how scarce computer memory once was in [our article on Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/).
