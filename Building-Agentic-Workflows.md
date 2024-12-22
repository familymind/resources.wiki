In this wiki, we are going to list interesting resources for building faster and efficient AI applications.

### LLMs Providers:

#### Llama and open-source models:

* Fastest Inference [SambaNova Fast inference](https://cloud.sambanova.ai/apis)
* Second Fastest Inference [Together AI](https://api.together.ai/)
* Cheapest provider [DeepInfra](https://deepinfra.com/)

### Tools and libraries:

#### How to get structured output from LLM:

* [Instructor](https://github.com/instructor-ai/instructor) is focused on one thing, getting structured LLM output efficiently and reliably.
* Use Pydantic classes for better data validation. Pro Tip: Errors thrown from Pydantic validations are used in the retry mechanism of Instructor, though if you want more control, define your own custom error message or class.
