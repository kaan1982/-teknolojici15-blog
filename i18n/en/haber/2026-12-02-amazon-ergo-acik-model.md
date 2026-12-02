---
title: "Amazon unveils Ergo, its first open-weight model, and Trainium3SR to speed it up"
excerpt: "The 1.1 trillion parameter Ergo is a coding model anyone can download and use commercially; with the new chip system it can generate 2,200 tokens per second."
hook: "Amazon opens the door"
fact: "1.1 trillion"
factLabel: "Ergo's total parameter count"
category: "News"
---
At its re:Invent conference in Las Vegas, Amazon made an announcement that changes its strategy: Ergo, the company's first open-weight AI model. The model can be downloaded from Hugging Face; you are free to run it on your own servers, fine-tune it, modify it and use it in commercial products. The only condition is to follow Amazon's acceptable use policy.

## Built for coding agents

Ergo uses a mixture of experts architecture with 1.1 trillion parameters in total, but only 55 billion of them are activated for each token. It can read a context of 1 million tokens and write up to 128 thousand tokens in a single response. According to Amazon, the model ranks first among US open models on all seven coding benchmarks it disclosed. It beats the previous generation of closed models from OpenAI and Anthropic but falls behind their latest ones. These comparisons are the company's own measurements.

## The real surprise is the chip

Alongside the model, Amazon also introduced a system called Trainium3SR. Here the Trainium3 chip reads the prompt, while new chips that keep the model in SRAM memory generate the response. On Trainium3 alone, Ergo produces more than 400 tokens per second; on this system it reaches up to 2,200 tokens. Amazon calls this version "Ergo Turbo". On Bedrock, the price is 1 dollar per million input tokens and 3 dollars per million output tokens. Trainium3SR is in limited preview for now.

Amazon senior vice president Peter DeSantis said that the fact that most of the best open models come from a handful of companies in China makes customers uneasy about supply continuity, security and regulation. In computing history, the roots of designing hardware and software together go back to [the first microprocessor, the Intel 4004](/yazi/intel-4004-ilk-mikroislemci/).

## Why does it matter?

Chinese labs such as Moonshot AI and DeepSeek have long been at the top of the open model rankings. Amazon's ambitious entry into this field heats up open model competition in the US. Designing the model and the chip together is also a move against Nvidia in the battle over speed and cost.
