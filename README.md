# Problem Solving

Practice code for algorithms, math and machine learning, mostly in C++ and Jupyter notebooks.

| Folder | Contents |
|---|---|
| [`algorithms/`](algorithms/) | C++ solutions: heaps, sorting, recursion and maths |
| [`machine-learning/`](machine-learning/) | PyTorch notebooks on neural network building blocks, and a small character-level language model |
| [`LLD-Challenges/`](LLD-Challenges/) | Third-party low-level design exercises, included for reference |
| [`List.txt`](List.txt) | Problems still to solve |

## Algorithms

Each file is a standalone program:

```bash
g++ algorithms/heaps/kthLargest.cpp && ./a.out
```

### Heaps

Based on Aditya Verma's video series.

- [K<sup>th</sup> largest element](algorithms/heaps/kthLargest.cpp)
- [K<sup>th</sup> smallest element](algorithms/heaps/kthSmallest.cpp)
- [Print K largest elements](algorithms/heaps/KLargestElements.cpp)
- [Sort a K-sorted array](algorithms/heaps/KSortedArray.cpp)
- [Find K closest numbers to a given number](algorithms/heaps/KClosest.cpp)
- [Print top k frequent numbers](algorithms/heaps/KFreq.cpp)
- [Frequency sort](algorithms/heaps/FreqSort.cpp)
- [Find K closest pairs to origin](algorithms/heaps/KClose-org.cpp)
- [Connect ropes to minimize the cost](algorithms/heaps/ConnectRopes.cpp)
- [Sum of elements between K1<sup>th</sup> smallest and K2<sup>th</sup> smallest elements](algorithms/heaps/Sum.cpp)

### Sorting

- [Selection sort](algorithms/sorting/selection.cpp)
- [Bubble sort](algorithms/sorting/bubble.cpp)
- [Insertion sort](algorithms/sorting/insertion.cpp)
- [Merge sort](algorithms/sorting/merge.cpp)
- [Heap sort](algorithms/sorting/heap.cpp)
- [Quick sort](algorithms/sorting/quick.cpp)

### Recursion

- [Factorial](algorithms/recursion/factorial.cpp)
- [Fibonacci](algorithms/recursion/fibonacci.cpp)
- [Height of a binary tree](algorithms/recursion/height.cpp)
- [Print 1 to n and n to 1](algorithms/recursion/n.cpp)
- [Sort an array](algorithms/recursion/sort.cpp)

### Maths

- [Number of factors](algorithms/maths/factorsCount.cpp)
- [Prime factors](algorithms/maths/primeFactors.cpp)

## Machine learning

My solutions to exercises from [TorchCode](https://github.com/duoan/TorchCode), which provides the problem statements and the `torch-judge` checks. The numbering follows TorchCode.

- [ReLU](machine-learning/01_relu.ipynb)
- [Softmax](machine-learning/02_softmax.ipynb)
- [Simple Linear Layer](machine-learning/03_linear.ipynb)
- [LayerNorm](machine-learning/04_layernorm.ipynb)
- [Softmax Attention](machine-learning/05_attention.ipynb)
- [Multi-Head Attention](machine-learning/06_multihead_attention.ipynb)
- [BatchNorm](machine-learning/07_batchnorm.ipynb)
- [RMSNorm](machine-learning/08_rmsnorm.ipynb)
- [Causal Self-Attention](machine-learning/09_causal_attention.ipynb)
- [Grouped Query Attention (GQA)](machine-learning/10_gqa.ipynb)
- [Sliding Window Attention](machine-learning/11_sliding_window.ipynb)
- [Linear Self-Attention](machine-learning/12_linear_attention.ipynb)
- [KV Cache Attention](machine-learning/14_kv_cache.ipynb)
- [SwiGLU MLP](machine-learning/15_mlp.ipynb)
- [Cross-Entropy Loss](machine-learning/16_cross_entropy.ipynb)
- [Dropout](machine-learning/17_dropout.ipynb)
- [Embedding Layer](machine-learning/18_embedding.ipynb)
- [GELU Activation](machine-learning/19_gelu.ipynb)
- [Kaiming Initialization](machine-learning/20_weight_init.ipynb)
- [Gradient Norm Clipping](machine-learning/21_gradient_clipping.ipynb)
- [2D Convolution](machine-learning/22_conv2d.ipynb)
- [Multi-Head Cross-Attention](machine-learning/23_cross_attention.ipynb)
- [Rotary Position Embedding (RoPE)](machine-learning/24_rope.ipynb)
- [Gradient Accumulation](machine-learning/31_gradient_accumulation.ipynb)

[`machine-learning/gpt/`](machine-learning/gpt/) trains a character-level language model on the Tiny Shakespeare text from [char-rnn](https://github.com/karpathy/char-rnn). The [notebook](machine-learning/gpt/bigram-and-attention.ipynb) works from a bigram model up to self-attention, and [`train.py`](machine-learning/gpt/train.py) adds position embeddings and multi-head attention. Run the script from inside that folder, because it reads `input.txt` from the current directory.

## Third-party code

`LLD-Challenges/` is a copy of the [LLD Playground](https://github.com/LLD-Playground/LLD-Challenges) project at commit `d49abbe`, included with its original README and [MIT license](LLD-Challenges/LICENSE). It is not my work.
