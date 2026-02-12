# Model Selection and Routing

**Author: Kiran Reddy**

Strategies for choosing and routing across multiple AI models to optimize performance, cost, and latency.

## Overview

In a world with a rapidly growing number of LLMs, choosing the right model for a specific task and efficiently routing requests across them is a critical challenge. This guide covers strategies for model selection, evaluation, and dynamic routing.

## Model Landscape

### Large Frontier Models

**Examples:**
- GPT-5.3-Codex (OpenAI) - Released Feb 2026
- Claude Opus 4.6 (Anthropic) - Released Feb 2026  
- Gemini 3 Pro (Google)
- Grok 4.1 (xAI)
- GPT-5.2 (OpenAI)

**Characteristics:**
- State-of-the-art reasoning and coding capabilities
- Large context windows (up to 1M+ tokens)
- Multimodal capabilities (vision, audio, text)
- Higher cost and latency
- Agentic capabilities for complex workflows

**Best For:**
- Complex reasoning and problem-solving
- Long-horizon coding projects
- Creative writing and content generation
- Strategy and planning tasks
- Multimodal understanding

### Open-Source Frontier Models

**Examples:**
- Llama 4 (Meta) - Up to 2T parameters with MoE
- DeepSeek V4 (DeepSeek) - Expected mid-Feb 2026
- Mistral 3 (Mistral AI)
- Qwen3 (Alibaba)
- Kimi K2.5 (Moonshot AI)

**Characteristics:**
- Competitive with closed-source models
- Can be self-hosted for privacy
- Lower inference costs
- Community-driven improvements
- Customizable and fine-tunable

**Best For:**
- Privacy-sensitive applications
- Cost optimization at scale
- Custom fine-tuning requirements
- On-premise deployment
- Research and experimentation

### Specialized & Small Models

**Examples:**
- GPT-5.3-Codex (OpenAI) - Specialized for coding
- Liquid LFM 2.5 (Liquid AI) - Ultra-fast inference (359 tokens/sec)
- Ministral 3B (Mistral) - Fast small model (293 tokens/sec)
- DeepSeek-Coder V4 (DeepSeek) - Advanced coding capabilities
- Qwen3-Coder-Next (Alibaba) - Specialized coding model

**Characteristics:**
- Optimized for specific tasks
- Lower latency (sub-second)
- Reduced costs
- Smaller context windows
- Edge deployment possible

**Best For:**
- Classification and routing
- Simple Q&A and RAG applications
- Real-time agent systems
- High-volume production workloads
- Resource-constrained environments

---

## Model Selection Criteria

### 1. Capability & Performance

**Evaluation Metrics:**
- **Reasoning**: Math, logic, chain-of-thought (MMLU, GPQA, FrontierMath)
- **Coding**: Code generation, debugging, long-horizon tasks (SWE-bench, HumanEval)
- **Knowledge**: Factual accuracy, domain expertise (TruthfulQA, specialized benchmarks)
- **Long Context**: Handling 100K+ token inputs (Needle in Haystack tests)
- **Multimodal**: Vision, audio, video understanding

**Benchmarking Resources:**
- Chatbot Arena (LMSYS) - Crowd-sourced ELO rankings
- LM Council Benchmarks - Comprehensive test suites
- Epoch AI Benchmarks - Research-grade evaluations
- Scale AI Evals - Enterprise benchmarking

### 2. Cost Optimization

**Pricing Tiers (as of Feb 2026):**
- **Frontier Models**: $10-30 per million input tokens
- **Mid-tier Models**: $1-5 per million input tokens
- **Small Models**: $0.10-0.50 per million input tokens
- **Open-Source Self-Hosted**: Infrastructure costs only

**Cost-Saving Strategies:**
- Use smaller models for simple tasks
- Cache common responses
- Implement prompt compression
- Leverage batch processing
- Self-host open-source models for high-volume use

### 3. Latency Requirements

**Latency Categories:**
- **Real-time (<500ms)**: Small models, streaming responses
- **Interactive (<2s)**: Mid-sized models with efficient routing
- **Background (>2s)**: Large frontier models for complex tasks

**Speed Leaders (Feb 2026):**
- Liquid LFM 2.5: ~359 tokens/second
- Ministral 3B: ~293 tokens/second
- Gemini 3: Optimized for low latency with high throughput

### 4. Context Window Needs

**Context Window Sizes:**
- **Short Context (4K-32K)**: Most general tasks
- **Medium Context (32K-200K)**: Document analysis, codebase understanding
- **Long Context (200K-1M+)**: Full repository analysis, book-length documents

**Long-Context Leaders:**
- Claude Opus 4.6: 1M+ tokens
- Gemini 3 Pro: 1M+ tokens  
- Llama 4: 10M token support (with iRoPE architecture)

---

## Dynamic Model Routing

### Routing Strategies

#### 1. Cascade Routing

Route requests through a sequence of models, starting with the smallest:

```
Request → Small Model (classifier) 
       → Medium Model (if confidence < threshold)
       → Large Model (if still uncertain)
```

**Benefits:**
- Significant cost savings (70-90%)
- Maintains quality for complex requests
- Reduces average latency

**Implementation:**
- Use confidence scores or internal metrics
- Set dynamic thresholds based on task type
- Monitor quality degradation

#### 2. Parallel Routing

Send requests to multiple models simultaneously:

```
Request → [Model A, Model B, Model C]
       → Aggregate responses
       → Return best answer
```

**Benefits:**
- Improved accuracy through consensus
- Redundancy and reliability
- A/B testing in production

**Trade-offs:**
- Higher costs (multiple API calls)
- Increased latency (wait for slowest)
- Complexity in aggregation logic

#### 3. Semantic Routing

Route based on request classification:

```
Request → Classify intent/domain
       → Route to specialized model
       → Return response
```

**Use Cases:**
- Coding queries → GPT-5.3-Codex or DeepSeek-Coder V4
- Ethical/safety queries → Claude Opus 4.6
- Multimodal queries → Gemini 3 Pro
- Fast agent routing → Liquid LFM 2.5
- Scientific queries → Zhipu GLM

#### 4. Load Balancing

Distribute requests across equivalent models:

```
Request → Load Balancer
       → [Model Instance 1, 2, 3, ...]
       → Return response
```

**Benefits:**
- Reduced rate limits
- Higher availability
- Cost optimization across providers

---

## Model Routing Frameworks

### Open-Source Tools

- **LangChain Router**: Built-in routing with confidence scoring
- **LlamaIndex Router**: Query engine with semantic routing
- **OpenRouter**: Multi-provider API with automatic failover
- **Not Diamond**: AI-powered model router with optimization
- **Portkey**: Gateway with routing, caching, and observability

### Cloud Platforms

- **AWS Bedrock**: Multi-model inference with routing
- **Google Vertex AI**: Model Garden with routing logic
- **Azure OpenAI**: Load balancing across deployments
- **OpenAI ChatGPT**: Native model selection in API

---

## Evaluation & Monitoring

### Key Metrics

- **Latency**: P50, P95, P99 response times
- **Cost**: Per-request and total spend
- **Quality**: Accuracy, helpfulness, safety
- **Throughput**: Requests per second
- **Error Rate**: Failed requests, timeouts

### A/B Testing

- Test multiple models for same use case
- Measure quality vs. cost trade-offs
- Gradually shift traffic to better performers
- Monitor for regressions

### Continuous Evaluation

- Run automated test suites
- Track benchmark scores over time
- Monitor user feedback and ratings
- Detect model drift or degradation

---

## Best Practices

1. **Start Simple**: Use a single flagship model, then optimize
2. **Measure First**: Establish baseline metrics before routing
3. **Use Smaller Models**: Default to smaller models, escalate when needed
4. **Cache Aggressively**: Cache common queries and responses
5. **Monitor Quality**: Track quality metrics alongside cost/latency
6. **Set Budgets**: Implement cost controls and rate limits
7. **Plan for Failures**: Have fallback models and error handling
8. **Stay Updated**: New models release frequently—test and update routing

---

## Future Trends

- **Efficiency Frontier**: Smaller models achieving frontier-level performance
- **Agentic Workflows**: Models working together in multi-agent systems
- **Specialized Models**: Purpose-built models for specific domains
- **Hybrid Deployment**: Mix of cloud, edge, and on-premise models
- **Automated Routing**: AI-powered systems that optimize routing decisions
- **Cost Convergence**: Open-source models approaching frontier quality

---

## Resources

- [Chatbot Arena Leaderboard](https://chat.lmsys.org/)
- [LM Council Benchmarks](https://lmcouncil.ai/benchmarks)
- [OpenRouter API Documentation](https://openrouter.ai/docs)
- [Portkey Gateway](https://portkey.ai/)
- [LangChain Router Guide](https://python.langchain.com/docs/modules/chains/foundational/router)

---

**Last Updated**: February 2026

---

*Created as part of the AI Learnings Knowledge Base.*