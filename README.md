# Multi-Head Self-Attention (Transformer)

## Overview

This project demonstrates a simple implementation of the Multi-Head Self-Attention mechanism, which is a key component of Transformer models.

The goal is to understand how attention works by applying it to a small example sentence.

---

## Input

Sentence used:
"I love tennis"

---

## What is Implemented

* Tokenization and embedding
* Query, Key, Value computation
* Scaled Dot-Product Attention
* Multi-Head Attention (with multiple heads)
* Concatenation and final linear layer

---

## Output

The model generates a new representation for each word based on attention scores, showing how each word relates to others in the sentence.

---

## Key Idea

Multi-Head Attention allows the model to focus on different relationships between words at the same time, resulting in a richer understanding of the input.

---

## Tools Used

* Python
* PyTorch

---

## Notes

This implementation is simplified for educational purposes to clearly demonstrate the core concepts of attention in Transformers.
