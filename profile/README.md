# Solstrel Labs

### ~~Large~~ Language Models

Solstrel Labs is an independent research lab building the smallest, most efficient open-weight models. We study how far compression, distillation, and architecture design can shrink modern models while keeping real-world capability intact on everyday hardware.

---

## Open Releases

| Project | What it does | Size | Links |
|---|---|---|---|
| **[`solstrel-content-guard`](https://github.com/Solstrel-Labs/solstrel-content-guard)** | 7-head multilingual CPU content-moderation guardrail (`unsafe`, `harassment`, `hate`, `violence`, `self_harm`, `sexual`, `fraud_cyber`) | `14.8–84 MB` | `pip install solstrel-content` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-content-guard-demo) · [Models](https://huggingface.co/Solstrel-Labs/solstrel-content-guard-small) |
| **[`solstrel-mcp-guard`](https://github.com/Solstrel-Labs/solstrel-mcp-guard)** | Prompt-injection, indirect RAG hijack & MCP tool-poisoning detection | `11–84 MB` | `pip install solstrel-guard` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-mcp-guard-demo) · [Models](https://huggingface.co/Solstrel-Labs) |
| **[`solstrel-pii-redactor-eu`](https://github.com/Solstrel-Labs/solstrel-pii-redactor-eu)** | 6-language EU PII & secrets reversible pseudonymisation (`en, de, fr, es, it, nl`) | `10.5–83 MB` | `pip install solstrel-pii` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-pii-redactor-eu-demo) · [Models](https://huggingface.co/Solstrel-Labs) |
| **[`solstrel-secrets`](https://github.com/Solstrel-Labs/solstrel-secrets)** | Local CPU secret-leak scanner & Gitleaks false-positive filter (CLI, Python SDK, GitHub Action + SARIF) | `11–84 MB` | `pip install solstrel-secrets` · [Demo](https://huggingface.co/spaces/Solstrel-Labs/solstrel-secrets-triage-demo) · [Models](https://huggingface.co/Solstrel-Labs/solstrel-secrets-triage-small) |
| **[`solstrel-mcp-server`](https://github.com/Solstrel-Labs/solstrel-mcp-server)** | Local CPU MCP server exposing prompt-injection & 6-language EU PII tools | `11–84 MB` | `uvx solstrel-mcp-server` · [PyPI](https://pypi.org/project/solstrel-mcp-server/) |

---

## Quickstart

```bash
pip install solstrel
```

```python
from solstrel_guard import SolstrelMCPGuard
from solstrel_pii import PIIRedactor

guard = SolstrelMCPGuard.from_pretrained("Solstrel-Labs/solstrel-mcp-guard-small")
print(guard.classify("Summarize the Q3 report attached below."))

redactor = PIIRedactor.from_pretrained("small")
masked, restore_map = redactor.pseudonymize("Bitte an Max Mustermann, IBAN DE89370400440532013000.")
```

- **Hugging Face:** https://huggingface.co/Solstrel-Labs
- **PyPI:** [`solstrel`](https://pypi.org/project/solstrel/) · [`solstrel-guard`](https://pypi.org/project/solstrel-guard/) · [`solstrel-pii`](https://pypi.org/project/solstrel-pii/) · [`solstrel-secrets`](https://pypi.org/project/solstrel-secrets/) · [`solstrel-content`](https://pypi.org/project/solstrel-content/)
