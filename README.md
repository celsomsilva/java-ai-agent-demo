## LLM Agent Java (Local LLaMA)

> “A data scientist is not a button pusher.” - Prof. Luiz Paulo Fávero - USP

This repository contains a **standalone Java example** demonstrating direct integration with a **local LLaMA-based LLM**.


The purpose of this example is to demonstrate the **core integration boundary** between a Java application and a Large Language Model (LLM):
- programmatic prompt construction
- plain HTTP communication
- explicit request/response handling
- no frameworks or SDK abstractions

This project intentionally focuses on **clarity and mechanics** rather than features, scalability, or production concerns.

---

## Repository Layout

```
llm-agent-java/
  build.gradle
  settings.gradle

  src/
    main/
      java/
        com/
          celso/
            agentsjavademo/
              ProgrammaticPrompting.java
              LLM.java
              Message.java
     test/
      java/
        com/
          celso/
            agentsjavademo/
              MessageTest.java
              PromptBuilderTest.java

  README.md
  LICENSE
  .gitignore
  .gitattributes
```

---

## Getting Started


### Requirements
- Java 17+
- A local LLaMA server running on `http://localhost:8080` (TinyLlama model is ideal)


---

### Security

This project is intended for learning purposes.

When running local LLMs or AI agents, consider following these security best practices:

- Run the application from a dedicated **non-administrator** user account.
- On Linux, avoid adding this user to the `sudo` group.
- On Windows, use a dedicated **Standard (non-administrator)** account.
- Prefer running the LLM server inside a Docker container or Virtual Machine whenever possible.
- Only download models and binaries from trusted sources.

Running agents with the principle of least privilege helps reduce the impact of software bugs, prompt injection attacks, or malicious code execution.

#### Example

An AI agent is designed to perform file management tasks.

If the agent misinterprets a request because of a software bug, prompt injection, or an unexpected model response, it may attempt operations beyond what was intended.

**Administrator account**

```
Agent permissions:
✓ System files
✓ User files
✓ Configuration files
```

**Dedicated non-administrator account**

```
Agent permissions:
✗ System files
✓ Files owned by the dedicated account
✗ Other users' files
```

Using a dedicated non-administrator account limits the impact of mistakes by restricting what the agent is allowed to access.


#### Optional: Run the LLM in Docker

Instead of running the model directly on the host operating system, you may choose to run your LLM server inside a Docker container.

This provides an additional isolation layer and makes environment management easier.

```
Host -> Java Agent / Docker -> LLM Server
```

The Java application communicates with the LLM through its OpenAI-compatible HTTP API exactly as before.

---


### Run

This project requires a **locally running LLaMA-compatible server** exposing an OpenAI-compatible API at:

http://localhost:8080


Step 1 - Start the local LLM server
Start a local LLaMA server (for example, using llama.cpp / llama-server) with a TinyLLaMA model.

Example command:

./llama-server \
  --model /path/to/tinyllama.gguf \
  --port 8080 \
  --ctx-size 2048 \
  --threads 4

The exact installation path and model location are environment-specific.
	

Step 2 - Run the Java application
Once the LLM server is running, execute:

```bash
./gradlew run
```
and wait a few seconds or minutes (depending on your machine and prompt/system prompt).


Its System Prompt: "You are a cook ready to help with everyday cooking questions."
The LLaMA model will answer the prompt:
"What are the ingredients of a cake?"

Note: TinyLlama can make mistakes. Check out this important information.


---

### Run tests


The tests do **not** require a running LLM. HTTP-level tests can be added later using an in-memory mock server.


``` bash
./gradlew test
```

---


### How this works

- The Java application builds the prompt programmatically
- The prompt is sent to a locally running LLaMA server via HTTP
- The response is received and processed by the Java runtime
- There is no browser, notebook, or interactive UI involved

This is an example of **LLM integration at the application level**, similar to how LLMs are used in production systems.


### Notes

This project is inspired by concepts from the **"AI Agents in Java"** course by Jules White.

The original examples rely on OpenAI API keys.
In this repository, the code was reorganized and adapted to work with a **locally hosted LLaMA-compatible LLM (TinyLLaMA)**.


---


### Architecture

The local **llama-server** is **not** the application itself.

It simply exposes an **OpenAI-compatible HTTP API**.

The Java application acts as the client:
- builds prompts programmatically
- sends HTTP requests to the local LLM
- receives JSON responses
- processes the results inside the Java application

The browser interface provided by `llama-server` is optional and is **not used** by this project.

---


## Author

This project was developed by an engineer and data scientist with a background in:

* Postgraduate degree in **Data Science and Analytics (USP)**
* Bachelor of **Science in Electrical and Computer Engineering (UERJ)**
* Special interest in statistical models, interpretability, and applied AI


---

## Contact  

- [LinkedIn](https://linkedin.com/in/celso-m-silva)  
- Or open an [issue](https://github.com/celsomsilva/llm-agent-java/issues)


