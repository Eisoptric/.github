<div align="center">

<img src="https://eisoptric.com/favicon.png" alt="Eisoptric" width="96" height="96" />

# Eisoptric

**Eisoptric LLC is an independent AI research company. We study how models learn and what they compute.**

[eisoptric.com](https://eisoptric.com) · [Research](https://eisoptric.com/research) · [Shoggoth](https://eisoptric.com/shoggoth) · [Posts](https://eisoptric.com/posts) · [About](https://eisoptric.com/about) · [中文](https://eisoptric.com/zh)

</div>

> *Γνῶθι σεαυτόν.*  
> Know thyself. Inscribed in the forecourt of the temple of Apollo at Delphi.

Our name comes from the Greek *eisoptron*, a mirror — *eis*, into, and *opt-*, to see. A trained model knows things nobody wrote down in its code. We look inside the network to see how that knowledge took shape and what the model does with it.

Rick Weng (Founder & Researcher) founded Eisoptric in Taiwan, where we conduct our research. Eisoptric LLC is registered in Wyoming, United States.

## What we study

| | Area | Question |
| --- | --- | --- |
| § 1 | **Pretraining dynamics** | At which checkpoint does a capability first appear? What changed in the network, and which training data drove the change? |
| § 2 | **Interpretability** | Which features and circuits explain a behaviour? Does the explanation survive a causal test against a random control? |
| § 3 | **Agent oversight** | Which tool calls should an agent be allowed to make, which need human approval, and what record would let us reconstruct what happened? |

Our first [research notes](https://eisoptric.com/research#notes) are in progress. Each will include the code and data behind the result, the controls we used and what the evidence leaves open.

## Shoggoth

**In preparation.** No Shoggoth model has been trained or released yet.

Shoggoth is a series of small language models we plan to train from scratch. To trace how a capability forms, we will repeat runs with just one change at a time — model size, random seed or data order.

For each model we plan to release every checkpoint, the exact data order, the training code and configuration, and our notes. Our long-term aim is what we call an *understandable Yog-Sothoth* — a far more capable system whose computation we can still follow.

[About Shoggoth →](https://eisoptric.com/shoggoth)

## Tools from our work

| Tool | What it is | Links |
| --- | --- | --- |
| [**Eisoptric Workbench**](https://github.com/Eisoptric/Workbench) | Where we run experiments and look inside models. It keeps the question, the code, every sample and our findings together as plain files. Apache 2.0. | [Releases](https://github.com/Eisoptric/Workbench/releases) · [Page](https://eisoptric.com/app) |
| [**Eisoptric MCP Gateway**](https://github.com/Eisoptric/MCP-gateway-backend) | A self-hosted gateway that checks each tool call against policy, holds calls that need human approval and records what ran. Apache 2.0. | [Article](https://eisoptric.com/posts/mcp-gateway) · [System whitepaper](https://eisoptric.com/posts/mcp-gateway#whitepaper) |

We ended the hosted MCP Gateway service in December 2026. To run your own, follow the [API quick start](https://github.com/Eisoptric/MCP-gateway-backend#quick-start), then set up the [console](https://github.com/Eisoptric/MCP-gateway-frontend#quick-start).

## Contact

General and collaboration · [hello@eisoptric.com](mailto:hello@eisoptric.com)  
[Report a security issue privately](https://eisoptric.com/about#disclosure) · [security@eisoptric.com](mailto:security@eisoptric.com)
