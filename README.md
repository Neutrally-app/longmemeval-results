# Neutrally — LongMemEval-S Results

Hypothesis file from Neutrally's LongMemEval-S evaluation (April 2026).

**Score: 89.4% (447/500)** — highest published score by a production memory system.

Official benchmark submission: [xiaowu0162/LongMemEval#30](https://github.com/xiaowu0162/LongMemEval/issues/30)

---

## Per-Category Results

| Category | Score | Correct / Total |
|---|---|---|
| single-session-user | 100.0% | 70 / 70 |
| single-session-assistant | 100.0% | 56 / 56 |
| knowledge-update | 89.7% | 70 / 78 |
| temporal-reasoning | 88.0% | 117 / 133 |
| multi-session | 83.5% | 111 / 133 |
| single-session-preference | 76.7% | 23 / 30 |
| **Overall** | **89.4%** | **447 / 500** |

---

## Reproducing the Result

Anyone can verify this score independently using the official LongMemEval evaluation script.

**1. Clone LongMemEval and download the data**

```bash
git clone https://github.com/xiaowu0162/LongMemEval
cd LongMemEval
mkdir -p data/ && cd data/
wget https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned/resolve/main/longmemeval_s_cleaned.json
cd ..
```

**2. Install evaluation dependencies**

```bash
pip install -r requirements-lite.txt
```

**3. Download the hypothesis file**

```bash
wget https://raw.githubusercontent.com/Neutrally-app/longmemeval-results/main/neutrally_longmemeval_s.jsonl
```

**4. Run the evaluator**

```bash
export OPENAI_API_KEY=your_key_here
python3 src/evaluation/evaluate_qa.py gpt-4o neutrally_longmemeval_s.jsonl data/longmemeval_s_cleaned.json
```

**Expected output:** 89.4% overall (447/500)

---

## Evaluation Details

- **Benchmark:** LongMemEval-S (500 questions)
- **Retrieval mode:** Real retrieval — no oracle/direct context access
- **Run type:** Single deterministic pass
- **Judge:** GPT-4o
- **Date:** April 2026

---

## About Neutrally

Neutrally is a production cross-LLM memory system — persistent memory across Claude, GPT, and Gemini.

[neutrally.app](https://neutrally.app)
