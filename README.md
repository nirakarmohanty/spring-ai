# Spring AI

This repository is a hands-on study project for building AI-powered applications with
[Spring AI](https://docs.spring.io/spring-ai/reference/) and Spring Boot.

The examples are intended to demonstrate how to integrate large language models (LLMs),
external data, and application logic while using familiar Spring Framework patterns such
as dependency injection, configuration properties, and REST controllers.

> **Status:** This repository is in the initial setup stage. The topic roadmap is
> documented below and examples will be added progressively.

## Learning Topics

### 1. Chat models

- Configuring chat model providers
- Sending synchronous and streaming prompts
- Working with system and user messages
- Controlling model options such as temperature and maximum tokens
- Handling model-specific and provider-agnostic configuration

### 2. Prompt engineering

- Using plain-text prompts
- Reusable prompt templates
- Few-shot prompting
- Variable binding with `PromptTemplate`
- Keeping prompts maintainable and testable

### 3. Structured output

- Mapping model responses to Java records and POJOs
- Generating JSON responses
- Extracting lists and nested objects
- Validating and handling incomplete model output

### 4. Embeddings

- Generating text embeddings
- Comparing semantic similarity
- Preparing documents for retrieval
- Understanding embedding dimensions and provider choices

### 5. Retrieval-Augmented Generation (RAG)

- Loading and splitting documents
- Generating and storing embeddings
- Vector-store querying
- Combining retrieved context with chat prompts
- Building a retrieval pipeline for application-specific knowledge

### 6. Tool calling

- Defining application functions that an AI model can invoke
- Passing structured tool parameters
- Returning tool results to the model
- Designing tools with clear descriptions and validation
- Combining multiple tools in a conversation

### 7. AI conversation memory

- Maintaining chat history
- Passing conversational context to prompts
- In-memory and persistent memory approaches
- Handling context limits and message summarization

### 8. Model Context Protocol (MCP)

- Using MCP-compatible tools and resources
- Configuring MCP clients
- Separating application tools from model orchestration
- Building reusable Spring AI integrations

### 9. Multimodal AI

- Sending text and image inputs
- Working with image, audio, and document content
- Provider-specific capabilities and fallbacks
- Building media-aware REST endpoints

### 10. AI observability and evaluation

- Tracing and logging prompts and responses
- Measuring latency and token usage
- Building repeatable evaluation datasets
- Comparing prompt and model behavior
- Applying cost and safety controls

## Suggested Project Structure

As examples are added, modules may follow a structure similar to this:

```text
spring-ai/
├── chat-model/
├── prompt-template/
├── structured-output/
├── embeddings/
├── rag/
├── tool-calling/
├── chat-memory/
├── mcp/
└── multimodal/
```

Each module should focus on one concept and include its own setup instructions, runnable
examples, and tests where applicable.

## Prerequisites

- A supported JDK
- Maven or Gradle
- An IDE such as IntelliJ IDEA or VS Code
- A Spring AI-compatible model provider account
- A provider API key for examples that call a hosted model

Specific versions and build instructions will be included with the first runnable
Spring Boot module.

## Configuration

Keep credentials outside source control. Use environment variables or Spring configuration
files that are excluded from version control.

For example:

```bash
export SPRING_AI_OPENAI_API_KEY="<your-api-key>"
```

Use placeholder values only in checked-in example configuration. Never commit real API
keys or credentials.

## Running Examples

Detailed run commands will be added for each module. A typical Spring Boot module will use:

```bash
./mvnw spring-boot:run
```

or:

```bash
./gradlew bootRun
```

## Implementation Guidelines

- Prefer Spring's configuration and dependency-injection conventions.
- Keep provider credentials and environment-specific values outside Git.
- Use interfaces and small services so examples can be replaced or tested.
- Add input validation and safe error handling for HTTP endpoints.
- Document required API keys, model names, and any external services.
- Keep sample prompts and tests deterministic where possible.
- Avoid sending private or sensitive data to external AI services.

## Learning Roadmap

- [ ] Create the first Spring Boot chat application
- [ ] Add prompt-template examples
- [ ] Demonstrate structured output with Java records
- [ ] Add embeddings and vector-store examples
- [ ] Build an end-to-end RAG application
- [ ] Add tool-calling examples
- [ ] Add conversation memory
- [ ] Explore MCP integrations
- [ ] Add multimodal examples
- [ ] Add observability and evaluation examples

## Useful References

- [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/)
- [Spring Guides](https://spring.io/guides)

## Contributing

1. Use focused changes for each Spring AI topic.
2. Add setup and run instructions for every new module.
3. Keep provider API keys and secrets out of commits.
4. Use small, reproducible examples that explain one concept clearly.
