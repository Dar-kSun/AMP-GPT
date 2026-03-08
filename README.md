# AMP-GPT: Generative AI for Antimicrobial Peptides

## Overview
AMP-GPT is a lightweight, character-level, decoder-only Transformer neural network built from scratch in PyTorch. It is designed to autonomously learn the sequence "grammar" of known antimicrobial peptides (AMPs) and generate novel, short-chain amino acid sequences with high predicted bactericidal activity. 

This model serves as the computational generation engine for accelerating the discovery of peptides used in biomimetic antimicrobial surfaces, such as those developed for the Nanofang project.

## Architecture Details
* **Vocabulary Size (`vocab_size`):** ~25 (20 standard amino acids + control tokens)
* **Context Length (`block_size`):** 50 amino acids
* **Network:** Multi-head self-attention, layer normalization, and residual pathways optimized for compute-efficient training on short protein sequences.

## Motivation
Designing short peptides that can puncture bacterial cell walls is a major bottleneck in biomaterial engineering. By training an autoregressive language model on open-source AMP databases, we can hallucinate novel sequences that maintain critical physical structures (like alpha-helices) required to destroy bacteria, significantly reducing wet-lab trial and error.

## Author
* Dar-kSun
* Department of Bioscience and Biotechnology, IIT Kharagpur (Roll: 24BT10016)