# Local LLM on DigitalOcean

**Project ID:** MST-010  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

fox-ollama live (165.227.218.157, VPC: 10.108.0.5). llama3.1:8b works, qwen3:14b OOMs on 8GB. Decision: stay 8GB, reassess weekly. Next: configure as OpenClaw provider.

---

## Tasks (4 total)


### ✅ DONE (4)

#### T-100: Research LLM options (Llama 3.x, Mistral, Qwen) for DO specs

Tested qwen3:14b (OOMs on 8GB), llama3.1:8b (works)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-101: Set up Ollama/vLLM on DO droplet

fox-ollama live: 165.227.218.157, VPC: 10.108.0.5:11434

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-102: Configure OpenClaw to use local LLM as provider

Ollama provider configured, alias `llama`

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-103: Benchmark latency/quality vs cloud models

Benchmark doc at knowledge/infrastructure/llm-benchmark-2026-02.md, script at tools/llm/benchmark_llm.py

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

