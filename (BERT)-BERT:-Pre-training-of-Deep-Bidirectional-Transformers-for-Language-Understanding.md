# BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding
# (BERT)

Arxiv Link: https://arxiv.org/pdf/1810.04805.pdf

Devlin J, Chang MW, Lee K, Toutanova K. Bert: Pre-training of deep bidirectional transformers for language understanding. arXiv preprint arXiv:1810.04805. 2018 Oct 11.


## Summary

BERT combines the best ideas [ELMo]((ELMo)-Deep-contextualized-word-representations) and [Attention Is All You Need]((The-Transformer)-Attention-Is-All-You-Need) to create a large _pre-trained_ language model which fine-tunes well to downstream tasks.


## Architecture Details

### Tokenization

WordPiece.

### Embeddings for multi-segment tasks

Separate Embeddings for different Segment Types.

### Positional Encoding

Learnable Positional Embeddings.

### Attention Mechanism




## Training Details

### Pre-training Data

### Pre-training Method

Masked Language Modelling:
* Cover % of tokens

Next Sentence Prediction:
* Feed Sentence 1 and Sentence 2

### Finetuning Data

### Finetuning Method


## Evaluation

### Evaluation Datasets

### Evaluation Results


## Author's Conclusions