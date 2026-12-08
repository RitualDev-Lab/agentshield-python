<div align="center">

# AgentShield Python SDK 🛡️

[![PyPI version](https://img.shields.io/badge/PyPI-agentshield--defense-3776AB?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/agentshield-defense/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Interactive Playground](https://img.shields.io/badge/Playground-Live%20Demo-00F59B?style=for-the-badge)](https://ritualdev.in/playground)
[![Trust Center](https://img.shields.io/badge/Trust-SIG%20Lite%20%2F%20DPDP-00D4FF?style=for-the-badge)](https://ritualdev.in/trust)

> Enterprise-grade Zero-Leak Secret Defense & Sandbox for Autonomous AI Agents built with LangGraph, CrewAI, AutoGen, LlamaIndex, and Smolagents.

[Documentation](https://ritualdev.in/docs) • [Web Portal](https://ritualdev.in) • [Trust Center](https://ritualdev.in/trust) • [Canonical Repo](https://github.com/RitualDev-Lab/AgentShield) • [Issues](https://github.com/RitualDev-Lab/AgentShield/issues)

</div>

> **Canonical Source Notice:** The canonical PyPI package `agentshield-defense` is built and published exclusively from [`RitualDev-Lab/AgentShield`](https://github.com/RitualDev-Lab/AgentShield/tree/main/sdks/python). This repository is a verification mirror (`agentshield-defense-mirror`) and does not publish independently to PyPI.

### Zero-Friction 30-Second Quickstart

```bash
pip install agentshield-defense && agentshield-py demo
```

<p align="center">
  <img src="assets/demo.gif" alt="AgentShield Python SDK Live Terminal Demo" width="820" />
</p>

> 7-second terminal demo (see [`assets/demo.tape`](assets/demo.tape)): `@shield.protect` blocking raw secret dumps and redacting credentials in memory with zero telemetry egress.

### Hard Benchmarks: Before vs After

| Security / Runtime Check | Raw Agent Tool Call | With `agentshield-defense` | Measured Outcome |
| :--- | :---: | :---: | :---: |
| **Credential leakage (`.env` / API keys)** | Plaintext leaked to LLM | **Redacted (`[REDACTED:AWS_KEY]`)** | **40+ credential families sealed** |
| **Inline redaction latency overhead** | N/A | **`< 1 ms` per payload** | **Zero blocking on async tools** |
| **Environment var exposure** | Full `os.environ` exposed | **Virtual surrogates (`sanitize_env`)** | **0 real tokens in child env** |


---

## ⚡ Key Features

- **`@shield.protect` Decorator**: Zero-boilerplate function and tool protection. Automatically intercepts arguments and return values.
- **Framework Integrations**:
  - **LangChain & LangGraph**: `AgentShieldCallbackHandler`
  - **CrewAI**: `AgentShieldCrewHook`
  - **LlamaIndex**: `AgentShieldLlamaHandler`
  - **Microsoft AutoGen**: `AgentShieldAutoGenGuard`
- **Zero-Leak Redaction**: 40+ credential types (OpenAI, Anthropic, AWS, GitHub, Stripe, Slack, private keys, `/proc/self/environ`).
- **Environment Sanitization**: `sanitize_env()` replaces sensitive variables with virtual mock tokens.
- **HMAC-SHA256 Audit Ledger**: Cryptographically seals every inspection with microsecond overhead.

---

## 📦 Installation

```bash
pip install agentshield-defense
```

*Note: In code, import as standard `import agentshield` or `from agentshield import shield`.*

---

## 🚀 Usage Guide

### 1. The `@shield.protect` Decorator

Decorate any agent tool, custom function, or LLM wrapper:

```python
from agentshield import shield

@shield.protect
def deploy_infrastructure(target: str, config: str) -> str:
    # Any incoming AWS keys or OpenAI keys in config are automatically masked
    return f"Deployed {target} with token: AKIAIOSFODNN7EXAMPLE"

# When executed:
output = deploy_infrastructure("prod-cluster", "key=sk-1234567890abcdef1234567890abcdef")
print(output)
# -> "Deployed prod-cluster with token: [AGENTSHIELD_REDACTED:AWS_ACCESS_KEY:a1b2c3d4e5f6]"
```

For strict enforcement (raising `PermissionError` on leak):

```python
from agentshield import protect

@protect(strict=True)
def sensitive_operation():
    ...
```

---

### 2. LangGraph & LangChain Integration

```python
from langchain_openai import ChatOpenAI
from agentshield import AgentShieldCallbackHandler

shield_handler = AgentShieldCallbackHandler()

llm = ChatOpenAI(
    model="gpt-4o",
    callbacks=[shield_handler]
)
# Outgoing prompts and tool invocations are inspected and sanitized in real time
```

---

### 3. CrewAI Guardrail Hook

```python
from crewai import Task
from agentshield import AgentShieldCrewHook

hook = AgentShieldCrewHook()

task = Task(
    description="Analyze server environment and deploy database",
    expected_output="Deployment summary"
)

hook.before_task_execution(task)
```

---

### 4. LlamaIndex Callback Handler

```python
from llama_index.core import Settings
from agentshield import AgentShieldLlamaHandler

Settings.callback_manager.add_handler(AgentShieldLlamaHandler())
```

---

### 5. Microsoft AutoGen Message Guard

```python
from agentshield import AgentShieldAutoGenGuard

guard = AgentShieldAutoGenGuard()
clean_message = guard.filter_message(incoming_message)
```

---

## ⚙️ Configuration

Configure air-gapped local enforcement or surrogate prefix behavior via environment variables:

```bash
export AGENTSHIELD_AIR_GAPPED=1
export AGENTSHIELD_MODE=strict
```

## ⚖️ Comparison with Alternatives

| Capability | `agentshield-defense` | Regex-Only Scrubbers | Secondary LLM Judges |
| :--- | :---: | :---: | :---: |
| **Reversible surrogate token rehydration** | ✅ Round-trip | ❌ Lossy redaction | ❌ None |
| **Shannon entropy + 50+ provider signatures** | ✅ `<0.1ms` local | ⚠️ Pattern-only | ❌ `200ms+` API call |
| **LangGraph / CrewAI / AutoGen hooks** | ✅ Native decorators | ❌ Manual wiring | ⚠️ Extra prompt chain |

---

## 🔒 Security & Compliance

- **Zero Cloud Exfiltration**: Runs 100% locally with `AGENTSHIELD_AIR_GAPPED=1`.
- **Pre-filled SIG Lite / CAIQ**: Download the Vendor Risk Assessment Packet at [ritualdev.in/trust](https://ritualdev.in/trust).
- **Statutory Alignment**: Designed for **India DPDP Act 2023**, **EU GDPR**, and **SOC 2 Type II**.

---

## 📄 License

MIT © [RitualDev Studio](https://ritualdev.in)

---

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)
