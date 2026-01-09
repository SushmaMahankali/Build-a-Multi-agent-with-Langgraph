# Build-a-Multi-agent-with-Langgraph

WHAT IS LANGGRAPH?

Langgraph is an open source AI agent framework designed to build, deploy and manage complex generative AI agent workflows. It provides a set of tools and libraries that enable users to create, run and optimize large language models in a scalable and efficient manner. Langgraph uses the power of graph-based architectures to model and manage the intricate relationships between various components of an AI agent workflow.

LangGraph allows us to code this relay race.

Nodes: These are the agents or functions.

Edges: These are the rules of who goes next.

State: This is the shared memory.

THE SETUP:

I'm using Ollama here to run a local LLM (Llama 3). This means i doesn't need any OpenAI API key to follow along

Step 1: Defining the Shared State
Think of the AgentState as a shared clipboard that hangs on the office wall. Every agent can read from it and write to it. This ensures that when the Researcher finds something.

Step 2: The Researcher Agent
Our first employee is the Researcher. Their job is simple: take a topic, search DuckDuckGo, and paste the results onto the clipboard.

Step 3: The Writer Agent
This agent uses Llama 3 (via Ollama). It reads the research_data found by the previous agent and drafts the content.

Step 4: Wiring the Graph
This is the key part. We define the workflow. It is a linear path: Start -> Researcher -> Writer -> End.

Step 5: Running the System

When I run this script, I can see the logs in my terminal:

The researcher will print that it is looking up “The future of AI Agents”.
A pause will occur while it fetches data from DuckDuckGo.
The writer will print that it is a draft.
A pause will occur while Llama 3 generates the text.
Final Output: A concise blog post appears, generated based on the actual search results.
