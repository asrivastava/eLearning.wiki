# Microsoft Azure AI Foundry

Azure AI Foundry is a unified platform to discover, evaluate, customize, and operationalize AI models and agents at enterprise scale.

This page gives a practical overview of the core workflows:
- Model selection
- Agent development
- Fine-tuning
- Responsible AI and safety
- Evaluation
- Agent observability
- Foundry Agent Service and tool integration

## 1. Model Selection

Azure AI Foundry makes model selection easier through the Model Catalog and built-in evaluation tools.

### Model Catalog
- Explore foundation and specialized models.
- Compare capabilities, context windows, pricing, and modality support.

### Benchmarking and Leaderboards
- Use benchmark views and leaderboards to compare models on quality, speed, and cost dimensions.
- Shortlist candidates based on your scenario requirements.

### Playground and Evaluation
- Test prompts in the playground before deployment.
- Run evaluation workflows to compare models using the same prompts and datasets.

## 2. Agent Development in Azure AI Foundry

Agent development in Foundry combines orchestration, grounding, and tool usage.

### Azure AI Foundry SDK
- Build and manage end-to-end agent workflows programmatically.
- Integrate model calls, tools, and data sources in one pipeline.

### RAG (Retrieval-Augmented Generation)
- Ground responses with your own documents and knowledge bases.
- Improve factuality and relevance by retrieving context at runtime.

### Tool Integration
- Extend agents with external capabilities such as APIs, databases, and business systems.
- Add custom tools and MCP-compatible tools for structured function calling.

## 3. Fine-Tuning

Fine-tuning adapts a foundation model to your domain, style, or task.

### Data Format
- Use JSONL datasets for training and validation.
- Typical records include instruction, input context, and expected output.

### Workflow
1. Choose a foundation model.
2. Upload and prepare training data.
3. Provide validation data and apply validation rules.
4. Configure advanced settings and start training.

### Hyperparameters
- Batch size: Number of samples processed per optimization step.
- Learning rate: Lower values are slower but usually more stable.
- Epochs: Number of full passes over the training dataset.

### Deployment
- A fine-tuned model is published as a new model asset.
- Deploy it to a new endpoint for application consumption.

## 4. Responsible AI and Safety

A practical control flow in Foundry:

UI -> System Message + Grounding -> Safety Systems -> Model

### Safety Controls
- Content filters for:
  - Violence
  - Hate and unfairness
  - Sexual content
  - Self-harm
- Prompt Shields to reduce jailbreak and prompt injection risk.

## 5. Evaluation

Use both manual and automated evaluation to measure quality and risk.

### Manual Evaluation
- Human feedback loop (for example, thumbs up or thumbs down).
- Useful for subjective quality and product fit checks.

### Automated Evaluation
Evaluators can include:
- AI-assisted quality metrics:
  - Coherence
  - Fluency
  - Similarity
  - Groundedness
- NLP metrics:
  - F1-score
  - BLEU
  - METEOR
  - ROUGE
- Risk and safety metrics:
  - Violent content
  - Sexual content
  - Self-harm

### Typical Evaluation Flow
1. Create a hub and project.
2. Deploy a model.
3. Import a JSONL evaluation dataset (for example, question and expected answer).
4. Run evaluations in Foundry or Prompt Flow.
5. Compare outputs and iterate.

## 6. Agent Observability

Operational excellence for agents is built on three pillars:

### 1) Evaluation
- Continuous quality and safety checks across versions.

### 2) Tracing
- OpenTelemetry-based traces.
- End-to-end traceability for explainability and root-cause analysis.

### 3) Production Monitoring
- In-production operational analytics.
- Azure Monitor and Application Insights integration.

## 7. Azure AI Agent Service and Frameworks

### Foundry Agent Service (formerly Azure AI Agent Service)
- Build, deploy, and scale AI agents with managed infrastructure.

### Microsoft Agent Framework (formerly Semantic Kernel in this context)
- SDK to build, customize, and execute AI agents.

### Tool Integration Patterns
- Add custom tools to extend business capabilities.
- Use MCP tools for interoperable tool ecosystems.

## Suggested Implementation Path

1. Start with Model Catalog and playground testing.
2. Add grounding through RAG.
3. Integrate required tools and APIs.
4. Evaluate quality and safety (manual + automated).
5. Add tracing and production monitoring.
6. Fine-tune only when prompt engineering and RAG are not enough.

## Summary

Azure AI Foundry provides a complete lifecycle for AI apps and agents:
- Select the right model.
- Ground and extend with tools.
- Fine-tune when needed.
- Apply responsible AI controls.
- Evaluate continuously.
- Observe and operate reliably in production.
