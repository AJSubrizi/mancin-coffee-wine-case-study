# AI Assistant Design

The AI assistant is designed as a practical sales assistant, not a generic chatbot. It answers questions about wine, coffee, delivery, and product recommendations using live catalog context.

## Goals

- Help customers choose products faster.
- Reduce friction for non-expert wine buyers.
- Provide useful answers even if the LLM provider is unavailable.
- Avoid hallucinating unavailable products.

## Request Flow

```mermaid
graph TD
    Request[Customer message] --> RateLimit[IP rate limit]
    RateLimit --> Validate[Message validation]
    Validate --> Catalog[Load in-stock catalog]
    Catalog --> Cache[5-minute product cache]
    Cache --> Prompt[Build catalog-aware prompt]
    Prompt --> Groq{Groq API available?}
    Groq -->|Yes| LLM[LLM response]
    Groq -->|No / timeout| Fallback[Deterministic fallback]
    LLM --> Response[Assistant reply]
    Fallback --> Response
```

## Product Context

The assistant receives product fields that matter for recommendation quality:

- name;
- description;
- price;
- category;
- quantity;
- producer/cantina;
- region;
- vintage/annata;
- grape/vitigno;
- pairing/abbinamento.

This allows the assistant to recommend based on real inventory, not a static prompt.

## Fallback Strategy

The fallback logic recognizes common intents:

- delivery questions;
- light lunch wine suggestions;
- special dinner wine suggestions;
- digestifs/amari/grappa;
- coffee/capsules/pods;
- general catalog overview.

This protects UX when:

- the API key is missing;
- Groq is down;
- the request times out;
- the quota is exhausted.

## Safety and Cost Controls

- 20 requests/minute per IP.
- 500 character message cap.
- 15-second provider timeout.
- Product catalog cache to reduce DB reads.
- Controlled temperature for balanced recommendations.

## Future Improvements

- Add embeddings for semantic product search.
- Add a recommendation scoring layer before LLM prompt generation.
- Track common questions for admin insights.
- Add tool-calling style APIs for product search and cart actions.
- Move rate limiting to Redis for multi-instance deployment.
