---
layout: post
title: "Example writeup (delete me)"
tags: [example]
summary: A placeholder showing the table of contents, math, code and figures.
---
**Paper:** [title](https://arxiv.org/) · **Authors:** names

## TL;DR
A placeholder showing the formatting available.

## Math
Inline math such as $$\mathbf{x}_i \in \mathbb{R}^d$$ sits inside a sentence.

$$
\begin{aligned}
\mathrm{Attention}(Q, K, V) &= \mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
\end{aligned}
$$

## Code
```python
def softmax(x):
    z = np.exp(x - x.max(axis=-1, keepdims=True))
    return z / z.sum(axis=-1, keepdims=True)
```

## Figure
![A box labeled figure]({{ "/assets/img/example/figure.svg" | relative_url }})
