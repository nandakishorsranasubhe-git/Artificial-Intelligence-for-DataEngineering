# Phase 1: Generative AI and LLM Fundamentals

Theory syllabus and completion criteria for this phase. Projects are collected in the root README.

### 1.1 Concepts

- Artificial intelligence, machine learning, deep learning, and generative AI.
- Predictive models versus generative models.
- LLMs, multimodal models, hosted models, and open-weight models.
- Common uses: extraction, classification, summarization, question answering, code assistance, and generation.
- Limitations: hallucinations, stale knowledge, nondeterminism, context limits, and sensitivity to input wording.

### 1.2 How language models work

- Tokens, tokenizers, vocabularies, and token IDs.
- Transformer components: embeddings, attention, positional information, and decoder blocks.
- Pretraining, instruction tuning, fine-tuning, and inference.
- Context windows, model size, quantization, and inference latency at a conceptual level.
- Why a model predicts likely next tokens and what this means for reliability.

### 1.3 Model interaction

- System, developer, user, and assistant messages.
- Zero-shot and few-shot prompting.
- Clear instructions, relevant context, examples, and output constraints.
- Temperature and sampling controls; deterministic behavior and its limits.
- Structured outputs, JSON Schema, parsing, and validation.
- Streaming, asynchronous requests, batching, rate limits, retries, timeouts, and error handling.
- API keys, secret management, token counting, and cost estimation.
- Tool/function calling as a structured request to application code; the model does not execute tools by itself.
- Provider/model selection by quality, latency, context, data handling, availability, and total cost.

### Completion check

Explain tokens, context windows, model inference, structured output, and why LLM output needs validation. Implement an API call with robust error handling and cost/latency logging.
