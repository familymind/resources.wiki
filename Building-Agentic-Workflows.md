In this wiki, we are going to list interesting resources for building faster and efficient AI applications.

### LLMs Providers:

#### Llama and open-source models:

* Fastest Inference [SambaNova Fast inference](https://cloud.sambanova.ai/apis)
* Fast AI Inference with competitive pricing [groq](https://console.groq.com/settings/billing)
* Second-Fastest Inference [Together AI](https://api.together.ai/)
* Cheapest provider [DeepInfra](https://deepinfra.com/)

### Tools and libraries:

#### How to get structured output from LLM:

* [Instructor](https://github.com/instructor-ai/instructor) is focused on one thing, getting structured LLM output efficiently and reliably.
* Use Pydantic classes for better data validation. Pro Tip: Errors thrown from Pydantic validations are used in the retry mechanism of Instructor, though if you want more control, define your own custom error message or class.
* Use `response_format` method, if you are using OpenAI — _only supported starting from gpt-4o and later versions_-

### Agentic framework:

#### [Pydantic AI](https://ai.pydantic.dev/)

PydanticAI is a Python Agent Framework designed to make it less painful to build production grade applications with Generative AI.

Highlights:

* Dependency Injection System: you could easily embed dependencies into your system prompts that will be injected at runtime to provide more context and one more layer of validation. Example: ``` agent.run(user_prompt="What is my order status?", deps=customer) ```
* Structured Responses: Harnesses the power of [Pydantic](https://docs.pydantic.dev/latest/) to [validate and structure](https://ai.pydantic.dev/results/#structured-result-validation) model outputs, ensuring responses are consistent across runs.
