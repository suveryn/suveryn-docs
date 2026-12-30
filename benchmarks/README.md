# Benchmarks

| Date | Benchmark | Summary |
|---|---|---|
| October 2026 | [Hardware benchmark](2026-10-hardware-benchmark.md) | OCR, local LLM (Mistral Small 3.2 24B and Qwen3.8-27B), several users at once, prompt caching and long documents on an RTX 4090, with recommended dev-pod and on-premises specs. |
| November 2026 | [Answer checks](2026-11-answer-checks.md) | How many planted mistakes the checks catch and how many correct answers they flag: fixed rules against the model reading the answer a second time, and number words typed by hand against the standard's. |
| November 2026 | [A round on real documents](2026-11-real-documents.md) | Eleven real contracts and deeds, 106 questions: how many answers pass the checks, what the checks report, the model's second reading and marking by meaning on real answers, two models, reading time, a second round on a 24 GB card and a third with every playbook and several people at once, and a fourth with Mistral within 24 GB. Counts only. |
| November 2026 | [Our reader against standard recognisers](2026-11-reader-vs-recognisers.md) | The reader of amounts, numbers and dates against Microsoft Recognizers-Text, dateparser and text2num on its 89 cases, and why it stays. |
| December 2026 | [Qwen4 as the default model](2026-12-qwen4.md) | Qwen4 35B-A3B against Qwen3.8-27B: speed, GPU memory and why the minimum card is now 32 GB, core's regression tests, and questions on real cases. Counts only. |
| December 2026 | [The whole product within a 32 GB card](2026-12-a-32-gb-card.md) | The core the appliance pins, both models, with a 32 GB card's memory: answers on thirteen real documents, reading time, several people at once on long documents, GPU memory, and the appliance's setup, backup and restore. Counts only. |

The [scripts](scripts/) used for the hardware benchmark and for the reader against standard recognisers are standalone and not part of [suveryn-core](https://github.com/suveryn/suveryn-core); the answer checks and the round on real documents are measured by core's own tests.
