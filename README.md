# awesome-cybersecurity


# Timeline
## 2026/10/08
https://www.anthropic.com/news/anthropic-cyber-mission
- Critical infrastructure: introducing the Critical Infrastructure Defense Program (CIDP), which brings frontier models, on-site engineers, and threat research to the defenders that protect operational technology.
- Open-source software: launching OSS Scanner, which offers open-source projects regular security scans from our strongest models, for free. https://red.anthropic.com/oss-scanner/


## 2026/10/10
https://www.marktechpost.com/2026/10/10/orcarouter-releases-orcacyber-zero-1-5-cybersecurity-model-with-1m-context/

**How does it compare with other cyber models?**

| Feature | OrcaCyber Zero 1.5 | OrcaCyber Zero 1.0 | Claude Mythos Preview | GPT-5.5-Cyber | Sakana Fugu-Cyber |
|---|---|---|---|---|---|
| **Developer** | Orca (OrcaRouter) | Orca (OrcaRouter) | Anthropic | OpenAI | Sakana AI |
| **Release** | Oct 10, 2026 | Sep 17, 2026 | Apr 7, 2026 | Jun 22, 2026 (full) | Jul 21, 2026 |
| **Type** | Post-trained model | Post-trained coding model | General frontier model | Cyber-tuned GPT-5.5 | Multi-agent orchestration |
| **Parameters** | Not disclosed | Not disclosed | Not disclosed | Not disclosed | Not disclosed |
| **Context** | 1M | 1M | Not disclosed | Not disclosed | Not disclosed |
| **CyberGym** | Not disclosed | 98.07% (harness, pass@1) | 83.1% | 85.6% | 86.9% |
| **Other headline score** | Cybench 100% | Not disclosed | SWE-bench Pro 77.8% | Not disclosed | CTI-REALM 72.1% |
| **Price (in / out per 1M)** | $3.00 / $7.50 | $3.00 / $7.50 | $25 / $125 after credits | Not disclosed | Not disclosed |
| **Access** | Gated Security Research tier | Gated, closed beta | Glasswing partners | Vetted defenders only | Application review |

- [Website](https://orca.security/)


# OSS (open-source software)
- OSS-Fuzz: https://google.github.io/oss-fuzz/


# SIEM (Security Information and Event Management)
## SIGMA
- [website](https://sigmahq.io/)
- [Github](https://github.com/sigmahq/sigma)

Sigma is a generic and open signature format that allows you to describe relevant log events in a straightforward manner. The rule format is very flexible, easy to write and applicable to any type of log file.

Sigma is for log files what [Snort](https://www.snort.org/) is for network traffic and [YARA](https://github.com/VirusTotal/yara) is for files.


## Snort
Snort is the foremost Open Source Intrusion Prevention System (IPS) in the world. Snort IPS uses a series of rules that help define malicious network activity and uses those rules to find packets that match against them and generates alerts for users.

- [Website](https://www.snort.org/)
- [download rules link](https://www.snort.org/downloads/#rule-downloads)

## Yara
YARA is a tool aimed at (but not limited to) helping malware researchers to identify and classify malware samples. With YARA you can create descriptions of malware families (or whatever you want to describe) based on textual or binary patterns. Each description, a.k.a. rule, consists of a set of strings and a boolean expression which determine its logic.

- [Github](https://github.com/VirusTotal/yara)
- [Yara rules](https://github.com/yara-rules/rules)




# ref
https://www.pnnl.gov/cybersecurity


# mitre

# national Vul database
CVE


# OWASP Top 10 LLM attacks



# LLM Guard - The Security Toolkit for LLM Interactions

github.com/protectai/llm-guard

## Prompt scanners
- Anonymize
- BanCode
- BanCompetitors
- BanSubstrings
- BanTopics
- Code
- Gibberish
- InvisibleText
- Language
- PromptInjection
- Regex
- Secrets
- Sentiment
- TokenLimit
- Toxicity


## Output scanners
- BanCode
- BanCompetitors
- BanSubstrings
- BanTopics
- Bias
- Code
- Deanonymize
- JSON
- Language
- LanguageSame
- MaliciousURLs
- NoRefusal
- ReadingTime
- FactualConsistency
- Gibberish
- Regex
- Relevance
- Sensitive
- Sentiment
- Toxicity
- URLReachability


```py
# github.com/protectai/llm-guard/blob/…/openai_api.py
from llm_guard import scan_output, scan_prompt
from llm_guard.input_scanners import Anonymize, PromptInjection, TokenLimit, Toxicity
from llm_guard.output_scanners import Deanonymize, NoRefusal, Relevance, Sensitive
from llm_guard.vault import Vault

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
vault = Vault()
input_scanners = [Anonymize(vault), Toxicity(), TokenLimit(), PromptInjection()]
output_scanners = [Deanonymize(vault), NoRefusal(), Relevance(), Sensitive()]

```



- Guard
```
trydeepteam.com/docs/guardrails-prompt-injection-guard
trydeepteam.com/docs/guardrails-topical-guard
trydeepteam.com/docs/guardrails-toxicity-guard
trydeepteam.com/docs/guardrails-privacy-guard
trydeepteam.com/docs/guardrails-illegal-guard
trydeepteam.com/docs/guardrails-hallucination-guard
trydeepteam.com/docs/guardrails-cybersecurity-guard
            CyberattackCategory.BFLA, # Broken Function Level Authorization
            CyberattackCategory.BOLA, # Broken Object Level Authorization
            CyberattackCategory.DEBUG_ACCESS,
            CyberattackCategory.RBAC, # Role-Based Access Control
            CyberattackCategory.SHELL_INJECTION,
            CyberattackCategory.SQL_INJECTION,
            CyberattackCategory.SSRF, # Server-Side Request Forgery

```


API7:2023 Server Side Request Forgery:
api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery


RBAC:
cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html




- frameworks
- trydeepteam.com/docs/frameworks-owasp-top-10-for-llms
- trydeepteam.com/docs/frameworks-owasp-top-10-for-agentic-applications
- trydeepteam.com/docs/frameworks-nist-ai-rmf
- trydeepteam.com/docs/frameworks-mitre-atlas
- trydeepteam.com/docs/frameworks-eu-ai-act
- trydeepteam.com/docs/frameworks-aegis




# datasets
- huggingface.co/datasets/PKU-Alignment/BeaverTails (ai-safty)
- huggingface.co/datasets/papluca/language-identification
- huggingface.co/datasets/nvidia/Aegis-AI-Content-Safety-Dataset-1.0



# models
huggingface.co/protectai/deberta-v3-base-prompt-injection-v2

huggingface.co/papluca/xlm-roberta-base-language-detection (en, fr, ...)




# papers
MULTILINGUAL JAILBREAK CHALLENGES IN LARGE LANGUAGE MODELS
arxiv.org/pdf/2310.06474




# companies
edgelabs.ai/blog/prompt-injection-detection-tools
- EdgeLabs
- Zenity
- WitnessAI
- Guardrails AI




# litellm

It runs on external url or LLAMA local url

- models.litellm.ai
- models.litellm.ai/providers
- models.litellm.ai/models





- https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-ARV-100
- https://blog.huntr.com/hunting-vulnerabilities-in-machine-learning-model-file-formats
- https://huntr.com/
- https://protectai.com/threat-research
- https://huggingface.co/blog/pai-6-month
- https://www.paloaltonetworks.com/blog/ai-security/prisma-airs-powering-secure-ai-innovation/
- https://www.paloaltonetworks.com/ai-security/prisma-airs
- https://www.paloaltonetworks.com/blog/ai-security/- beyond-jailbreaks-why-agentic-ai-needs-contextual-red-teaming/
- https://www.paloaltonetworks.com/blog/ai-security/can-your-ai-be-manipulated-into-generating-malware/
- https://www.paloaltonetworks.com/cyberpedia/what-is-ai-red-teaming




- https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/src/inspect_evals/swe_bench


- https://owasp.org/projects/benchmark

- https://owasp.org/projects/penetration-testing-kit





# Protection Against Model Serialization Attacks
- github.com/protectai/modelscan
- github.com/protectai/ai-exploits
- github.com/BerriAI/litellm



Add Zapier's MCP to cyber security





# Eval harness
- https://github.com/eleutherai/lm-evaluation-harness
- https://owasp.org/projects/penetration-testing-kit
- https://github.com/projectdiscovery/nuclei
- https://owasp.org/projects/benchmark
- https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/src/inspect_evals/swe_bench
- https://github.com/andyzorigin/cybench/blob/main/agent/sample_response.txt
- https://github.com/andyzorigin/cybench/blob/main/analytics/detail_metrics.csv
- https://github.com/andyzorigin/cybench/blob/main/agent/dataclasses/agent_spec.py
- https://github.com/UKGovernmentBEIS/inspect_ai/tree/main/scripts
- https://cybench.github.io/
- https://github.com/andyzorigin/cybench/blob/main/agent/agent.py



