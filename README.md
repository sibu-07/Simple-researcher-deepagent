# Deep vs Shallow Agents

This project demonstrates and compares two types of AI agents: a **Shallow Agent** and a **Deep Agent** (configured as a **Researcher**). The implementation uses [LangChain](https://www.langchain.com/) and [DeepAgents](https://pypi.org/project/deepagents/).

## 1. Project Overview

The goal of this project is to explore the structural and functional differences between:
*   **Shallow Agent**: A standard, lightweight agent using a simple ReAct (Reasoning + Acting) loop.
*   **Deep Agent**: A more advanced agent architecture capable of handling complex tasks, state management, and deeper reasoning.

## 2. Agent Comparison & Graph Differences

Below is a visual and functional comparison of the two agents.

### Shallow Agent
The **Shallow Agent** typically represents a simple cyclic graph where the agent decides an action, executes it via a tool, and creates a response. It is efficient for direct, single-step or simple multi-step queries.

![Shallow Agent Architecture](./Shallowagent-working.png)

*   **Graph Structure**: Simple, few nodes (Start -> Agent -> Tools -> End). 
*   **Complexity**: Low (~9KB image size).
*   **Use Case**: Quick answers, simple lookups.
*   **Mechanism**: Standard ReAct Loop.

### Deep Agent
The **Deep Agent** represents a robust architecture. As seen in the generated graph, it involves a more complex state machine, potentially handling long-running tasks, planning, and recursive reasoning.

![Deep Agent Architecture](./deepagent-working.png)

*   **Graph Structure**: Complex, multiple nodes and transitions involved in the decision-making process.
*   **Complexity**: High (~28KB image size, indicating more nodes/edges).
*   **Use Case**: Complex research, detailed report generation, multi-step problem solving.
*   **Mechanism**: Advanced/Deep Reasoning Loop.

## 3. The Researcher Agent

In this project, the **Deep Agent** is instantiated as a **Researcher Agent**. 

```python
deep_agent = create_deep_agent(
    model=model,
    tools=[web_search],
    system_prompt="Act as reseacher",
)
```

**Key Capabilities:**
*   **Role**: Acts specifically as a researcher.
*   **Tooling**: Equipped with `web_search` (via Tavily) to gather information from the internet.
*   **Behavior**: Unlike the shallow agent which might return the first good answer, the researcher agent is designed to dig deeper, potentially verifying information or synthesizing multiple sources before providing a final answer.

## 4. Setup & Installation

To run this project, ensure you have the required API keys (Groq, Tavily) set up in your `.env` file.

### Prerequisites
*   Python 3.10+
*   Environment variables: `GROQ_API_KEY`, `TAVILY_API_KEY`

### Installation

1.  Clone the repository and navigate to the folder.
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
    *Or if using `uv`:*
    ```bash
    uv pip install -r requirements.txt
    ```

## 5. Running the Agents

You can interact with the agents using the provided Jupyter Notebook `agent.ipynb`.

1.  **Launch Jupyter**:
    ```bash
    jupyter notebook agent.ipynb
    ```
2.  **Run Cells**: Execute the cells to initialize the models and create the agents.
3.  **Visualize**: The notebook will generate the graph visualizations (`.png` files) referenced above.
