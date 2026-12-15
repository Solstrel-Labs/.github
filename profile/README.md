# Solstrel Labs

### ~~Large~~ Language Models

Most real-world AI workloads do not need a 70B parameter model or a GPU cluster. **Solstrel Labs** is an independent research lab building the smallest, most efficient open-weight models that retain frontier-grade utility on commodity CPUs — shipped ungated under **Apache-2.0** with enterprise compliance built in.

---

## Research & Engineering Principles

- **Maximum Utility per Megabyte:** Vocabulary slicing, cross-family distillation, representation alignment, structured pruning, and calibrated INT8/QUInt8 quantization — compressing heavy transformer capabilities into **10–85 MB** models that run in milliseconds on CPU.
- **Zero-Friction Production Use:** Every release works out of the box with standard `transformers.pipeline` as well as zero-PyTorch ONNX Runtime SDKs (`pip install solstrel`). No gated weights, no external API dependencies.
- **Verifiable & Auditable by Default:** Every model ships with clean permissive license lineage (`LICENSE_CHAIN.json`), CycloneDX AI-BOMs (`bom.cdx.json`), calibration data, SHA-256 checksums, `ARB_PACKET.md`, and 1-click Colab CPU notebooks to benchmark on your own data before adopting.

---

## Current Open Releases

| Release | Domain | Size & CPU Latency | Install & Try |
|---|---|---|---|
| **[`solstrel-mcp-guard`](https://github.com/Solstrel-Labs/solstrel-mcp-guard)** | Prompt-injection, indirect RAG/email hijack & MCP tool-poisoning defense | `11 / 35 / 84 MB` ONNX · `3.5–22 ms` CPU | `pip install solstrel-guard` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-mcp-guard-demo) · [Benchmark on Your Data](https://colab.research.google.com/github/Solstrel-Labs/solstrel-mcp-guard/blob/main/examples/benchmark_my_data.ipynb) |
| **[`solstrel-pii-redactor-eu`](https://github.com/Solstrel-Labs/solstrel-pii-redactor-eu)** | 6-language EU PII & secrets reversible pseudonymisation (`0.00%` real Python code FPR) | `10.5 / 35 / 83 MB` ONNX · `3.5–20 ms` CPU | `pip install solstrel-pii` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-pii-redactor-eu-demo) · [Benchmark on Your Data](https://colab.research.google.com/github/Solstrel-Labs/solstrel-pii-redactor-eu/blob/main/notebooks/benchmark_my_data.ipynb) |

*Ongoing research areas include compact reasoning & verification models, looped/early-exit transformer architectures, and representation-aligned distillation.*

---

## Quickstart (`pip install solstrel`)

```python
from solstrel_guard import SolstrelMCPGuard
from solstrel_pii import PIIRedactor, RedactionPolicy

guard = SolstrelMCPGuard.from_pretrained("Solstrel-Labs/solstrel-mcp-guard-small")
print(guard.classify("Summarize the Q3 report attached below.", threshold=0.65))

redactor = PIIRedactor.from_pretrained("small")
masked, restore_map = redactor.pseudonymize(
    "Bitte an Max Mustermann, IBAN DE89370400440532013000.",
    policy=RedactionPolicy(exclude_entities={"ORGANIZATION", "DATE"}),
)
```

- **Models & Demos:** https://huggingface.co/Solstrel-Labs
- **Python Packages:** [`solstrel`](https://pypi.org/project/solstrel/) · [`solstrel-guard`](https://pypi.org/project/solstrel-guard/) · [`solstrel-pii`](https://pypi.org/project/solstrel-pii/)
