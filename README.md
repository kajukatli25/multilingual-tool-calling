# Beyond Translation: Constrained Argument Selection Fixes Validity, Not Correctness, in Multilingual Tool Calling

**Accepted at the NeSy-FM Workshop @ AAAI 2027** (Neuro-Symbolic AI in Large Foundation Models, non-archival)

Kshitij Dahiya, Saloni, Raaghav Kapoor, Sachin Gupta
Maharaja Agrasen Institute of Technology

[Read the paper](paper.pdf)

## Overview

A tool-calling agent can understand a multilingual request and still produce an argument the tool cannot execute. We test whether letting the model choose only from a tool's allowed values (enums, closed vocabularies, dates) fixes this, using a paired Hindi-English benchmark (300 scenarios, 600 examples, six tools).

## Key findings

| Method (Qwen2.5-7B-Instruct) | Execution success | Semantic accuracy |
|---|---|---|
| Vanilla generation | 32.0% | 29.2% |
| Prompt with allowed values + repair | 100.0% | 90.7% |
| Constrained selection + prompt values | 100.0% | 90.8% |

- Constraints make calls executable, but do not beat a strong prompt-and-repair baseline.
- Most remaining errors are date arithmetic, which constraints cannot fix.
- The selection score margin helps flag wrong calls: 99.5% accuracy when answering the most confident 80% (held-out scenarios). The gain over token probabilities is smaller on Qwen3-8B.

## Citation

```bibtex
@inproceedings{dahiya2027beyond,
  title     = {Beyond Translation: Constrained Argument Selection Fixes Validity, Not Correctness, in Multilingual Tool Calling},
  author    = {Dahiya, Kshitij and Saloni and Kapoor, Raaghav and Gupta, Sachin},
  booktitle = {NeSy-FM Workshop at AAAI 2027},
  year      = {2027},
  note      = {Non-archival workshop paper}
}
```
