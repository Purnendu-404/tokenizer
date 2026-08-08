# 🔤 Byte Pair Encoding (BPE) Tokenizer From Scratch in C++

> A production-style implementation of the **Byte Pair Encoding (BPE)** algorithm in modern C++, built completely from scratch without relying on external NLP or machine learning libraries.

This project demonstrates how modern Large Language Models preprocess raw text into subword tokens by learning an optimized vocabulary through iterative pair merging. It implements the complete BPE training pipeline, vocabulary generation, encoding, and decoding while emphasizing algorithmic clarity and performance.

---

## 🚀 Highlights

- ✅ Byte Pair Encoding (BPE) implementation from scratch
- ✅ Vocabulary learning using iterative pair merging
- ✅ Frequency-based merge selection
- ✅ Character-level token initialization
- ✅ End-of-word token handling (`</w>`)
- ✅ Bidirectional token ↔ ID mapping
- ✅ Text Encoding & Decoding
- ✅ Unknown token handling
- ✅ Greedy merge application
- ✅ Modern C++ (STL only)

---

## 🏗 Architecture

```
                 Training Corpus
                        │
                        ▼
             Character Tokenization
                        │
                        ▼
            Build Initial Vocabulary
                        │
                        ▼
         Count Adjacent Token Pairs
                        │
                        ▼
      Select Most Frequent Pair Merge
                        │
                        ▼
          Update Vocabulary & Corpus
                        │
                 Repeat N Merges
                        │
                        ▼
             Learned BPE Vocabulary
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
      Text Encoding              Text Decoding
```

---

## 🧠 Core Algorithms

- Character-level tokenization
- Pair frequency counting
- Greedy merge optimization
- Vocabulary construction
- Token-ID mapping
- BPE encoding
- BPE decoding



---

## ⚙️ Build

```bash
g++ tokenizer.cpp -std=c++17 -O2 -o tokenizer
```

Run

```bash
./tokenizer
```

---

## 📖 Example Workflow

### Input Corpus

```
low low low low low
lower lower
newest newest newest
```

↓

### Learned Merges

```
l + o   → lo
lo + w  → low
...
```

↓

### Vocabulary

```
ID 256 → low
ID 257 → er
ID 258 → newest
...
```

↓

### Encoding

```
Input:
low lower newest

↓

Token IDs:
256 271 283 ...
```

↓

### Decoding

```
256 271 283

↓

low lower newest
```

---

## 💡 Technical Concepts

- Byte Pair Encoding (BPE)
- Vocabulary Learning
- Subword Tokenization
- Greedy Algorithms
- Frequency Analysis
- Hash Maps
- Ordered Maps
- STL Containers
- String Processing

---

## 📈 Time Complexity

| Operation | Complexity |
|----------|------------|
| Initial Vocabulary | O(N) |
| Pair Counting | O(N) |
| Best Pair Selection | O(P) |
| Merge Application | O(N) |
| Encoding | O(T × M) |
| Decoding | O(T) |

> **N** = Number of tokens, **P** = Unique token pairs, **T** = Tokens in input, **M** = Learned merges.

---

## 🎯 Learning Outcomes

This project demonstrates the complete implementation of the Byte Pair Encoding algorithm used by modern NLP systems to transform raw text into subword tokens before model inference.

It provides a clear understanding of:

- Vocabulary learning
- Token compression
- Subword segmentation
- Token-ID conversion
- Encoding and decoding pipelines

---

## 🚀 Future Improvements

- GPT-2 Byte-Level BPE
- Save & Load Vocabulary
- Save & Load Merge Rules
- Unicode Support
- Parallel Pair Counting
- Special Tokens (`<PAD>`, `<UNK>`, `<BOS>`, `<EOS>`)
- Streaming Tokenization
- Benchmarking & Performance Profiling

---


# 👨‍💻 Author

**Purnendu Majumder**

### ⭐ If you found this project useful, consider giving it a star!