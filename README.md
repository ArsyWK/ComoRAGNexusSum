<h1 align="center">COMORAG TO NEXUSSUM: REFINING MEMORY-ORGANIZED RAG INTO COHERENT LONG NARRATIVE SUMMARIES</h1>
<div align="center">
</div>

## Project Introduction
Long narratives such as novels are hard for Large Language Models: context windows are limited, information in the middle of long inputs gets lost, and characters and events must be tracked across chapters. Conventional RAG is stateless and single-step, so it struggles with questions that need global reasoning.

This project implements and adapts **ComoRAG**, a RAG framework with three-layer memory, and integrates **NexusSum**, a hierarchical multi-agent summarizer, into the *Try Answer* phase of ComoRAG's metacognitive loop. Both outputs are evaluated against BookSum reference summaries.


## Key Features ✨
- 🧠 Three-layer memory: veridical (OpenIE knowledge graph), semantic (UMAP–GMM hierarchical clustering), and episodic (chronological timeline summaries)
- 🤝 Zero-shot NexusSum pipeline: dialogue-to-narrative preprocessing, narrative summarization, and iterative compression
- 📊 Multiple evaluation metrics (ROUGE-1, ROUGE-2, ROUGE-L, BERTScore), each with precision, recall, and F1

---

## Directory Structure 📂
```
ComoRAG/
├── main_openai.py                       # Main program using OpenAI API
├── main_vllm.py                         # Main program using local vLLM server
├── script                              # Data processing and evaluation scripts
├── dataset/                             # Dataset directory
│   └── ...
├── src/comorag/                        # Core code
│   ├── ComoRAG.py                       # Main class and core logic
│   ├── utils/                           # Utility modules
│   ├── embedding_model/                 # Embedding model related
│   ├── llm/                             # LLM related
│   ├── prompts/                         # Prompt templates
│   ├── information_extraction/          # Information extraction
│   └── rerank.py, embedding_store.py    # Other core modules
├── requirements.txt                     # Dependencies
├── README.md                            # Project documentation
├── tocorpus.py                          # Converting raw text into json structured as prerequisite for chunk_doc_corpus.py
├── pdfTotext.py                         # Raw pdf into text with punctuation and whitespace removal
├── chunk_doc_corpus.py              # Document chunking script
└── eval_qa.py                       # QA evaluation script
```

---
## Data Preparation & Format 📄
- 📚 **Corpora** (English, from BookSum):

| Book | Segments |
|---|---|
| The Deerslayer | 6 |
| The Prince | 4,072 |

- 📝 **Reference summaries**: BookSum summaries, paired with each document
## Quick Start ⚡

### Requirements
- Docker (experiments ran on Debian Trixie)
- GPU: **RTX3050 16gb**
- Python: **3.10+**


### 1. Start the inference server
The project uses an OpenAI-compatible vLLM server.
```bash
vllm serve /path/to/your/model \
  --tensor-parallel-size 1 \
  --max-model-len 4096 \
  --gpu-memory-utilization 0.95
```
### 2. Configure main_vllm.py
```
# vLLM server configuration
vllm_base_url = 'http://localhost:8000/v1'  # vLLM server address
served_model_name = '/path/to/your/model'    # Model path

config = BaseConfig(
    llm_base_url=vllm_base_url,
    llm_name=served_model_name,
    llm_api_key="your-api-key-here",  # Any value, local server doesn't need real API key
    dataset='cinderella',
    embedding_model_name='/path/to/your/embedding/model',
    embedding_batch_size=4,
    need_cluster=True,
    output_dir='result/cinderella_vllm',
    save_dir='outputs/cinderella_vllm',
    max_meta_loop_max_iterations=5,
    is_mc=False,
    max_tokens_ver=2000,
    max_tokens_sem=2000,
    max_tokens_epi=2000
)
```
### 3. run program
```
python main_vllm.py
```

## Results 📈
F1 scores (×100):

| Book | System | ROUGE-1 | ROUGE-2 | ROUGE-L | BERTScore |
|---|---|---|---|---|---|
| The Prince | ComoRAG | 31.78 | 8.09 | 16.53 | 83.73 |
| The Prince | NexusSum | 27.19 | 3.54 | 15.79 | 83.60 |
| The Deerslayer | ComoRAG | 22.91 | 5.46 | 13.98 | 79.68 |
| The Deerslayer | NexusSum | 22.34 | 4.78 | 12.45 | 80.87 |

Neither system is a clear winner. On The Prince, ComoRAG's output is about 3.6× the reference length (ROUGE-1 recall 72.82, precision 20.33), while NexusSum's is about 1.2× (recall 30.10, precision 24.80). Its ROUGE lead there is largely explained by length.

Indexing produced knowledge graphs of up to 7,086 nodes and 120,874 edges.

## Known Issues & TODO 📝

### 🔧 Current Issues
- [ ] **Small sample**: two books, one summary per system, so no variance estimate or significance test
- [ ] **Length confound**: output lengths are not controlled
- [ ] **Coverage mismatch**: Deerslayer chapters and reference may not align, likely lowering recall
- [ ] **Limited metrics**: coherence, faithfulness, and plot coverage are not measured

### 🚀 Planned Features
- [ ] Evaluate on the full BookSum dataset (Wilcoxon signed-rank test with Bonferroni and Holm corrections)
- [ ] Length-controlled comparison
- [ ] Human evaluation and SummEval dimensions
- [ ] Fine-tuning or prompt optimization for NexusSum

## References 📚
- [ComoRAG](https://arxiv.org/abs/2508.10419)
- [NexusSum](https://arxiv.org/abs/2505.24575)
- [BookSum](https://arxiv.org/abs/2105.08209)
- [BERTScore](https://arxiv.org/abs/1904.09675)
- [SummEval](https://arxiv.org/abs/2007.12626)
- [Lost in the Middle](https://arxiv.org/abs/2307.03172)