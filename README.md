# 🧠 KDSH-RAG

### *Knowledge-Driven Stateful Hierarchical RAG for Long Narrative Reasoning*

<img width="2655" height="2993" alt="Frame 1 (2)" src="https://github.com/user-attachments/assets/0bea7913-b2e9-448d-a42c-33ff99de7825" />

---

## 🚨 IMPORTANT — READ THIS FIRST

### ▶️ How to Run a Quick Test

1. **Place your test file**
   Put `test.csv` **directly in the root folder** of the repository.

2. **Run the code**
   Execute python3 main_openai.py

3. **Result**
   After completion, a file named **`result.csv`** will be generated **in the root folder**.

📌 **No other setup is required for basic testing.**

---

## 📌 Dataset & Embeddings (Very Important)


* Precomputed embeddings are **available only for 2 novels**.
* To test **any other novel**, add the novel txt

### ▶️ How to Add a New Novel

1. Go to the `dataset/` directory
2. Create a new folder named after the novel

   ```text
   dataset/
   └── your_novel_name/
   ```
3. Inside that folder, add:

   ```text
   novel.txt
   ```



---

## 📖 What is KDSH-RAG?

**KDSH-RAG** is a **stateful, cognition-inspired Retrieval-Augmented Generation framework** designed for **long narrative reasoning** such as novels, stories, and multi-chapter documents.

Unlike classic RAG systems that operate in a single retrieval step, KDSH-RAG incrementally builds and consolidates knowledge across reasoning cycles.

> **Reason → Probe → Retrieve → Structure → Consolidate → Repeat**

---

## 🔥 Core Ideas

* 🧠 **Stateful Memory** — knowledge persists across reasoning cycles
* 🧱 **Vertical Knowledge Construction** — chunks → triplets → graphs
* 🕸️ **Graph-Organized Memory** — entity and relation-centric reasoning
* 🔁 **Iterative Probing** — targeted retrieval when reasoning stalls
* 📚 **Narrative-Focused Design** — built for long stories and evolving plots

---

## 🧩 High-Level Architecture

KDSH-RAG is organized into **three memory layers**:

### 1️⃣ Veridical Layer (Facts)

* Text chunking
* Triplet extraction
* Knowledge graph and hippograph construction

### 2️⃣ Semantic Layer (Meaning)

* Graph-aware summarization
* Embedding generation
* GMM-based semantic clustering

### 3️⃣ Episodic Layer (Reasoning State)

* Memory fusion
* Evidence consolidation
* Iterative answer refinement

---

## 📂 Project Structure

```text
KDSH-RAG/
├── test.csv                  # REQUIRED for testing
├── result.csv                # GENERATED after execution
├── main_openai.py
├── main_vllm.py
├── dataset/
│   ├── novel_1/
│   │   └── novel.txt
│   ├── novel_2/
│   │   └── novel.txt
│   └── your_new_novel/
│       └── novel.txt
├── src/
│   └── KDSHRag/
│       ├── KDSHRag.py
│       ├── information_extraction/
│       ├── memory/
│       ├── clustering/
│       ├── graph/
│       └── utils/
├── script/
│   ├── chunk_doc_corpus.py
│   └── eval_qa.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Requirements

* Python **3.10+**
* Linux (recommended)
* CUDA **12.x** (optional but recommended)

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Running the System

### ▶️ Using OpenAI API

```bash
python main_openai.py
```

Ensure:

* `test.csv` is present in the root directory
* API keys are set via environment variables

---

### ▶️ Using Local vLLM

1. Start vLLM server:

```bash
vllm serve /path/to/model \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.95
```

2. Run:

```bash
python main_vllm.py
```

---

## 📤 Output

After successful execution:

* ✅ **`result.csv`** will be created in the **root directory**
* Contains generated answers and associated metadata

---

## 🧪 Evaluation (Optional)

```bash
python script/eval_qa.py result.csv
```

Outputs evaluation metrics such as EM and F1.

---

## ⚠️ Known Limitations

* Embeddings are not auto-generated for new novels
* New novels must be added manually under `dataset/`
* Remote embedding models may require local tokenizer files

---

## 🛠️ Planned Improvements

* Automatic embedding generation
* Support for more embedding providers
* Improved memory compression strategies

---

## 📌 Acknowledgements

* Inspired by **HippoRAG**
* Extended with cognition-driven, stateful memory design

---

## 📬 Contact

Please open an Issue or Pull Request for questions, bugs, or extensions.
