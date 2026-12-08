# Tilak Parajuli

I study when automated evaluation of AI systems can be trusted, and how it fails under adversarial pressure: LLM judges and verifiers, error propagation in multi-agent pipelines, and red-teaming of LLM agents. I also run a production multi-agent LLM platform on AWS.

Kathmandu, Nepal · [tilakparajuli.name.np](https://tilakparajuli.name.np) · [Google Scholar](https://scholar.google.com/citations?user=WAKS2J4AAAAJ) · [ORCID](https://orcid.org/0009-0007-1545-8400) · [LinkedIn](https://www.linkedin.com/in/parajulitilak)

## Research

**Neither Blinding Nor a Jury, Neither Capability Nor Strategy: What Brings a Verifier to Reliability**
J. Kozman\*, T. Parajuli\*, A. Waddepalli\* (\*equal contribution). NeurIPS 2026 workshops: Trust-AI-Eval (TAE) and Who Verifies the Agents? (posters).
64,800 controlled verification calls. Blinding and juries do not make an LLM verifier reliable; grounding in an execution signal does. I owned the mathematics domain and built the prompt-parity test.
[OpenReview](https://openreview.net/forum?id=ddBZYvcs5e) · [code and traces](https://github.com/JohnnyKozman2007/llm-verifier-reliability)

**Which Verifier Catches What? Mapping Error Severity to Verifier Strategy in Multi-Agent LLM Pipelines**
T. Parajuli\*, J. Kozman\*, A. Waddepalli\* (\*equal contribution). Manuscript, SISTER 2026 AI/ML track. Not yet peer reviewed.
Controlled fault injection into a plan, solve and verify pipeline. Removing the verifier raises execution-stage error propagation on Claude Sonnet 4.6 from 2.9% to 27.3%.
[code, traces and paper source](https://github.com/parajulitilak/multiagent-error-propagation)

## Engineering

- [Travya](https://github.com/fuseai-fellowship/Travya---Agentic-AI-Powered-Travel-Companion): multi-agent travel planner on Google ADK with a critic loop and code-level checks. [Live demo](https://travya-app.pages.dev)
- [RAG pipeline for job data retrieval](https://github.com/parajulitilak/RAG-Pipeline-for-Job-Data-Retrieval): hybrid BM25 and dense retrieval with reranking.

## Contact

tilak.parajuli.58@gmail.com
