# GEN-AI 🤖

## Q. What is an LLM?

**LLM = Large Language Model**

An LLM is a type of **deep learning model** that is trained on a huge amount of text data and can understand and generate human-like language.

### Why is it called "Large Language Model"?

**1. Large:**
It is trained on a huge amount of text data such as books, articles, websites, documents, code, etc.

**2. Language:**
It works with human language such as English, Hindi, Spanish, etc. It can also work with programming languages such as Python, Java, C++, etc.

**3. Model:**
It is a deep learning model (neural network) that learns patterns and relationships from the data it is trained on.

---

## Where are LLMs used?

LLMs are used in:

* 🤖 Chatbots
* 🧠 AI assistants
* 🌐 Translation
* ✍️ Content generation
* 💻 Code generation
* 📚 Question answering
* 📝 Summarization

---

## How does an LLM generate an answer?

Suppose we ask:

> "What is Python?"

An LLM does not simply:

* ❌ Search Google for the answer
* ❌ Think exactly like a human
* ❌ Look up a fixed answer from a database

Instead, the model uses the **patterns and relationships it learned during training**.

It generates text by predicting what tokens are likely to come next, based on the context.

For example:

```text
Input → "Python is a"
           ↓
      predicts next token
           ↓
        "programming"
           ↓
      predicts next token
           ↓
        "language"
```

It continues this process to generate the complete response.

---

## Some popular LLMs

* GPT — OpenAI
* Gemini — Google
* Claude — Anthropic
* Llama — Meta
* Grok — xAI

There are many other LLMs and model families as well.

---

## 💡 Important Point

In Generative AI, we usually **don't build an LLM from scratch** because training a large model requires enormous amounts of data, computing power, time, and resources.

Instead, we learn how to **use existing/pre-trained LLMs effectively** to build applications such as chatbots, AI assistants, RAG systems, and other GenAI applications.

## 🔗 What is LangChain?

LangChain is a **framework/library that helps us build applications using Large Language Models (LLMs)**.

An LLM like GPT can understand and generate text, but a real application often needs more than just sending one prompt and getting one answer.

LangChain provides tools that make it easier to connect an LLM with things like:

* Prompts
* Chat history
* Documents
* Databases
* APIs and other tools
* Multiple steps/workflows
* Output formatting

In simple words:

> **LLM = The brain 🧠**
> **LangChain = The framework that helps us build an application around that brain 🛠️**

---

## 🤝 How is LangChain connected to an LLM?

LangChain does **not replace the LLM**.

Instead, LangChain helps our Python application **communicate with and use an LLM**.

For example:

```text
User
  ↓
Our Application
  ↓
LangChain
  ↓
LLM (GPT / Gemini / Claude / etc.)
  ↓
Response
  ↓
Our Application
  ↓
User
```

LangChain acts as a layer between our application and the LLM.

---

## 💡 Simple Example

Suppose we want to create a chatbot.

Without LangChain, we can directly call an LLM API:

```text
User → Python → LLM → Response
```

With LangChain, we can create a more organized workflow:

```text
User
 ↓
LangChain
 ↓
Prompt Template
 ↓
LLM
 ↓
Response Processing
 ↓
User
```

This becomes especially useful when our application gets more complex.

---

## 🧩 What can LangChain help us build?

LangChain can be used for applications such as:

* 🤖 AI Chatbots
* 🧠 AI Assistants
* 📚 Question-answering systems
* 🔎 RAG applications
* 📄 Document-based chatbots
* 🗄️ Applications connected to databases
* 🔧 AI systems that use external tools

---

## 🎯 Key Takeaway

**LangChain is not an LLM.**

It is a framework that helps developers **connect LLMs with prompts, data, tools, memory, and application logic** to build useful GenAI applications.

> **LLM provides the intelligence, while LangChain helps us organize and use that intelligence inside an application.**
## 🔗 LangChain Components

LangChain provides different components that help us build applications around LLMs.

### 1. Models 🧠

Models are the **LLMs or other AI models** that our application communicates with.

Examples:

* OpenAI models
* Gemini models
* Claude models
* Hugging Face models

**Simple idea:**

> Model = The AI that generates the response.
## Models

Models form the **intelligence layer** of a Generative AI application. They generate text, embeddings, or other outputs and connect our application to LLM providers such as OpenAI, Google, and Anthropic.

In practical Generative AI, there are **3 important types of models**:

### 1. Chat / Language Models 💬

Generate text and can:

* Answer questions
* Write code
* Summarize content
* Power chatbots and AI assistants

### 2. Embedding Models 🔢

Convert text into **numerical vectors**.

Used for:

* convert text into numbers (vectors)
* Ranking
* Finding similar content
* RAG applications

### 3. Multimodal Models 👁️🎵

Work with more than just text. They can process inputs such as:

* Text
* Images
* Audio
* Files
* Sometimes video

> **Chat/Language → Generate text**
> **Embedding → Convert text into vectors**
> **Multimodal → Work with multiple types of data**

---

### 2. Prompts 📝

Prompts are the **instructions or input** that we give to the model.

For example:

```text
"Explain Python to me like I am a beginner."
```

LangChain also provides **Prompt Templates**, which allow us to create reusable prompts with variables.

**Simple idea:**

> Prompt = Instructions given to the AI.


Without a prompt, the model has no clear direction. LLMs are powerful, but they are **not mind readers**.

The quality of the output often depends on **how clearly we instruct the model**.

> **Better prompt → Better output**

### Types of Prompts

### 1. Simple Prompt

A direct and straightforward instruction.

**Example:**

```text
Explain what Machine Learning is.
```

---

### 2. System + User Prompt

Modern chat models can use different types of instructions:

* **System Prompt** → Sets the model's behavior, tone, and rules.
* **User Prompt** → Contains the user's actual question or request.

**Example:**

```text
System: You are a helpful AI teacher.

User: Explain LLMs in simple terms.
```

---

### 3. Prompt Templates

Instead of writing the same prompt manually every time, we can create a **reusable template** with variables.

**Example:**

```text
Explain {topic} in simple terms.
```

Here, `{topic}` can be replaced dynamically.

**Useful for:** Building AI applications where the input changes.

---

### 4. Structured Output

Used when we want the model to return information in a **specific format**, such as JSON, bullet points, or fixed fields.

**Example:**

```text
Return the answer in JSON format with:
- definition
- example
```

This makes the output **structured and easier for applications to process**.

---

### 3. Chains 🔗

Chains allow us to **connect multiple steps together** to create a workflow.

For example:

```text
User Input
    ↓
Prompt
    ↓
LLM
    ↓
Process Response
    ↓
Final Answer
```

Instead of manually handling every step, LangChain can help organize these steps into a workflow.

A chain is a sequence of steps connected together.
instead of :
we create:
step1->step2->step3->Final output

Real AI application are not one-step.
example:
Summarize this article and translate it into hindi.
what actully happens?
1. Summarize text
2. Translate summary 
3. Return result

**Simple idea:**

> Chain = A sequence of steps connected together.

---

### 4. Memory 🧠💬

Memory allows an AI application to **keep track of previous conversation or information** so that the application can use it later.

For example:

```text
User: My name is Asha.
AI: Nice to meet you, Asha!

User: What is my name?
AI: Your name is Asha.
```

Without some form of conversation history, the model may not know what was said earlier.

**Simple idea:**

> Memory = Keeping track of relevant previous information.

---

### 5. Indexes 📚

Indexes help us **organize and retrieve information from external data**, such as documents, PDFs, websites, or databases.

They are especially useful when building **RAG (Retrieval-Augmented Generation)** applications.

A simple flow:

```text
Documents
    ↓
Process & Index
    ↓
Store Information
    ↓
Retrieve Relevant Information
    ↓
LLM
    ↓
Answer
``` 
LLMs:

Dont know your company data 
dont know private doucments
dont update in real time

so how do we solve this?
we connect external knowledge.
That system is called Retrieval 

**Simple idea:**

> Index = Helps the application organize and find useful information.

---

### 6. Agents 🤖🔧

Agents allow an LLM to **decide which tools or actions to use** to complete a task.

For example, an AI assistant might have access to:

* Calculator
* Search tool
* Database
* Weather API

The agent can determine which tool is useful for the user's request.

```text
User Question
      ↓
    Agent
      ↓
Decides what to use
      ↓
Tool / API / Database
      ↓
    LLM
      ↓
   Answer
```

**Simple idea:**

> Agent = AI that can decide which tools/actions to use.

---

## 🎯 Quick Summary

| Component   | Simple Meaning                            |
| ----------- | ----------------------------------------- |
| **Models**  | The AI/LLM                                |
| **Prompts** | Instructions given to the AI              |
| **Chains**  | Connected steps/workflows                 |
| **Memory**  | Keeps track of relevant information       |
| **Indexes** | Helps organize and retrieve external data |
| **Agents**  | AI that can choose and use tools          |

### 💡 Overall Idea

LangChain provides these components so we can connect an **LLM with prompts, data, conversation history, tools, and workflows** to build useful GenAI applications.

> **LLM = The intelligence 🧠**
> **LangChain = Tools and framework for building an application around it 🛠️**


 ## Practical Implementation of LLM

- Created a project folder and set up a separate virtual environment for the project.
- Installed the required Generative AI libraries and dependencies inside the environment.
- Stored API keys securely in a `.env` file instead of directly writing them in the Python code.
- Created a `chat.py` file to implement and run the LLM application.
- Before running the Python file, the virtual environment must be activated so that the project uses its installed dependencies.
- Using a virtual environment avoids installing the required packages repeatedly and keeps the project dependencies isolated and organized.


           from dotenv import load_dotenv
           
           load_dotenv()
           
           from langchain.chat_models import init_chat_model
           
           model = init_chat_model(
               "google_genai:gemini-2.5-flash",
               temperature=0.9,
               max_tokens=1000
           )
           
           prompt = "write a short story on AI"
           response = model.invoke(prompt)
           
           print(response.content)

  ### Important Parameters and Concepts

- `load_dotenv()` loads environment variables from the `.env` file, allowing sensitive information such as API keys to be kept separate from the source code.

- `init_chat_model()` initializes the chat-based LLM and provides a standard interface for interacting with the selected model.

- `"google_genai:gemini-2.5-flash"` specifies the **model provider** (`google_genai`) and the **model** (`gemini-2.5-flash`) being used.

- `temperature=0.9` controls the randomness and creativity of the model's output. Lower values produce more focused and predictable responses, while higher values allow more variation and creativity.

- `max_tokens=1000` defines the maximum number of tokens the model can generate in its response. Tokens can represent complete words, parts of words, or punctuation.

- `prompt` contains the instruction or input given to the LLM. Here, the model is instructed to generate a short story about AI.

- `model.invoke(prompt)` sends the prompt to the LLM and generates a response.

- `response` stores the response object returned by the model.

- `response.content` extracts the actual text generated by the LLM from the response object.

### Other Common LLM Parameters

- `top_p` controls how many probable token choices are considered during generation. Lower values make the output more focused, while higher values allow more diversity.

- `top_k` limits the number of highest-probability tokens considered when generating the next token.

- `stop` specifies sequences where the model should stop generating further output.

- `max_tokens` controls the maximum length of the generated response.

- `temperature` controls the randomness or creativity of the generated response.

