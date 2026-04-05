<h1 align="center">Turns Codebase into Easy Tutorial with AI</h1>

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
 <a href="https://discord.gg/hUHHE9Sa6T">
    <img src="https://img.shields.io/discord/1346833819172601907?logo=discord&style=flat">
</a>

## 🚀 Getting Started

1. Clone this repository
   ```bash
   git clone https://github.com/The-Pocket/PocketFlow-Tutorial-Codebase-Knowledge
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up LLM in [`utils/call_llm.py`](./utils/call_llm.py) by providing credentials. To do so, you can put the values in a `.env` file. By default, you can use the AI Studio key with this client for Gemini Pro 2.5 by setting the `GEMINI_API_KEY` environment variable. If you want to use another LLM, you can set the `LLM_PROVIDER` environment variable (e.g. `XAI`), and then set the model, url, and API key (e.g. `XAI_MODEL`, `XAI_URL`,`XAI_API_KEY`). If using Ollama, the url is `http://localhost:11434/` and the API key can be omitted.
   You can use your own models. We highly recommend the latest models with thinking capabilities (Claude 3.7 with thinking, O1). You can verify that it is correctly set up by running:
   ```bash
   python utils/call_llm.py
   ```

5. Generate a complete codebase tutorial by running the main script:
    ```bash
    # Analyze a GitHub repository
    python main.py --repo https://github.com/username/repo --include "*.py" "*.js" --exclude "tests/*" --max-size 50000

    # Or, analyze a local directory
    python main.py --dir /path/to/your/codebase --include "*.py" --exclude "*test*"

    # Or, generate a tutorial in Chinese
    python main.py --repo https://github.com/username/repo --language "Chinese"
    ```

    - `--repo` or `--dir` - Specify either a GitHub repo URL or a local directory path (required, mutually exclusive)
    - `-n, --name` - Project name (optional, derived from URL/directory if omitted)
    - `-t, --token` - GitHub token (or set GITHUB_TOKEN environment variable)
    - `-o, --output` - Output directory (default: ./output)
    - `-i, --include` - Files to include (e.g., "`*.py`" "`*.js`")
    - `-e, --exclude` - Files to exclude (e.g., "`tests/*`" "`docs/*`")
    - `-s, --max-size` - Maximum file size in bytes (default: 100KB)
    - `--language` - Language for the generated tutorial (default: "english")
    - `--max-abstractions` - Maximum number of abstractions to identify (default: 10)
    - `--no-cache` - Disable LLM response caching (default: caching enabled)

The application will crawl the repository, analyze the codebase structure, generate tutorial content in the specified language, and save the output in the specified directory (default: ./output).


<details>
 
<summary> 🐳 <b>Running with Docker</b> </summary>

To run this project in a Docker container, you'll need to pass your API keys as environment variables. 

1. Build the Docker image
   ```bash
   docker build -t pocketflow-app .
   ```

2. Run the container

   You'll need to provide your `GEMINI_API_KEY` for the LLM to function. If you're analyzing private GitHub repositories or want to avoid rate limits, also provide your `GITHUB_TOKEN`.
   
   Mount a local directory to `/app/output` inside the container to access the generated tutorials on your host machine.
   
   **Example for analyzing a public GitHub repository:**
   
   ```bash
   docker run -it --rm \
     -e GEMINI_API_KEY="YOUR_GEMINI_API_KEY_HERE" \
     -v "$(pwd)/output_tutorials":/app/output \
     pocketflow-app --repo https://github.com/username/repo
   ```
   
   **Example for analyzing a local directory:**
   
   ```bash
   docker run -it --rm \
     -e GEMINI_API_KEY="YOUR_GEMINI_API_KEY_HERE" \
     -v "/path/to/your/local_codebase":/app/code_to_analyze \
     -v "$(pwd)/output_tutorials":/app/output \
     pocketflow-app --dir /app/code_to_analyze
   ```
</details>

## 💡 Development Tutorial

- I built using [**Agentic Coding**](https://zacharyhuang.substack.com/p/agentic-coding-the-most-fun-way-to), the fastest development paradigm, where humans simply [design](docs/design.md) and agents [code](flow.py).

- The secret weapon is [Pocket Flow](https://github.com/The-Pocket/PocketFlow), a 100-line LLM framework that lets Agents (e.g., Cursor AI) build for you

- Check out the Step-by-step YouTube development tutorial:

<br>
<div align="center">
  <a href="https://youtu.be/AFY67zOpbSo" target="_blank">
    <img src="./assets/youtube_thumbnail.png" width="500" alt="Pocket Flow Codebase Tutorial" style="cursor: pointer;">
  </a>
</div>
<br>

# Chapter 1: Tutorial Generation Flow

Imagine you're handed a brand new, complex piece of software code – maybe it's from a friend, a coworker, or a popular project online. You stare at hundreds or thousands of lines of code, feeling completely lost. "Where do I even begin?" you wonder. "What does this code *do*? How do all the pieces fit together?"

That's the exact problem we're trying to solve with **PocketFlow-Tutorial-Codebase-Knowledge**! Our goal is to automatically turn any complex codebase into an easy-to-understand, beginner-friendly tutorial, using the power of AI.

At the very heart of this ambitious task is the **Tutorial Generation Flow**. Think of it as the project manager for the entire tutorial creation process. Just like a project manager doesn't do all the work themselves but orchestrates different teams and tasks, the "Tutorial Generation Flow" defines *what needs to happen*, and *in what order*, to transform raw code into a polished tutorial.

Its central use case is simple: **You provide a link to a GitHub repository, and it gives you back a complete, easy-to-read tutorial in Markdown format.**

## What is the Tutorial Generation Flow?

The Tutorial Generation Flow is essentially a **sequence of smart steps** that our AI agent follows. Each step has a specific job, and they work together, passing information from one to the next, until the final tutorial is ready.

Let's break down these key steps that make up our "project manager":

1.  **[Codebase Fetcher](02_codebase_fetcher_.md): The Data Collector**
    *   **Job:** This is the very first step. It's like sending someone to download all the project files from a given GitHub link or collect them from a local folder. It gathers all the raw code.

2.  **[Abstraction Identifier](03_abstraction_identifier_.md): The Concept Finder**
    *   **Job:** Once we have all the code, this step reads through it. It's like having a super-smart detective who can look at the code and say, "Aha! These are the 5 most important ideas or 'abstractions' that make this project tick." For example, in a web app, it might identify "User Authentication," "Database Management," or "API Endpoints."

3.  **[Relationship Analyzer](04_relationship_analyzer_.md): The Connection Mapper**
    *   **Job:** Now that we know the main ideas, this step figures out how they talk to each other. It's like drawing a map showing how "User Authentication" connects to "Database Management" (e.g., users are stored in the database). This helps us understand the project's structure.

4.  **[Chapter Orderer](05_chapter_orderer_.md): The Story Planner**
    *   **Job:** With the main ideas and their connections identified, this step decides the best way to explain them. It's like a seasoned storyteller arranging the chapters of a book so that each concept is introduced logically and builds upon the last, making the entire tutorial easy to follow.

5.  **[Chapter Generator](06_chapter_generator_.md): The Writer**
    *   **Job:** This is where the actual writing happens! For each ordered concept, this step crafts a detailed, beginner-friendly chapter. It explains what the concept is, why it's important, and might even provide simplified code examples.

6.  **[Tutorial Combiner](07_tutorial_combiner_.md): The Bookbinder**
    *   **Job:** Finally, once all individual chapters are written, this step takes them and stitches them together into one complete tutorial document, making sure everything looks neat and organized.

Together, these steps form the "Tutorial Generation Flow" – a robust process that orchestrates the journey from raw code to a clear, comprehensive tutorial.

## How to Use the Tutorial Generation Flow

As a user, you don't directly interact with each individual step. Instead, you interact with the overall "Tutorial Generation Flow" through a simple command. Our main script, `main.py`, is the entry point for this entire process.

To generate a tutorial, you just need to run `main.py` and tell it which codebase to analyze:

```bash
python main.py --repo https://github.com/The-Pocket/PocketFlow
```

**What happens here?**

1.  You type the command into your terminal, telling our program to start.
2.  `main.py` acts as the director, taking your request (the GitHub link) and passing it to the "Tutorial Generation Flow."
3.  The flow then begins its orchestrated sequence, starting with collecting the code, identifying concepts, and so on, until a full tutorial is generated in your `output` folder!

Here's a simplified look at the command you'd run and what happens immediately after:

```python
# This is how you run the program from your terminal
# python main.py --repo https://github.com/The-Pocket/PocketFlow --language "English"
# ... (inside main.py) ...

# Display starting message with repository/directory and language
print(f"Starting tutorial generation for: {args.repo or args.dir} in {args.language.capitalize()} language")
print(f"LLM caching: {'Disabled' if args.no_cache else 'Enabled'}")

# Create the flow instance (this loads our "project manager" plan)
tutorial_flow = create_tutorial_flow()

# Run the flow! (This kicks off all the steps we talked about)
tutorial_flow.run(shared)
```

After you run the command, you'll see messages like the print statements above, confirming the process has started. Then, the `tutorial_flow.run(shared)` command takes over, and behind the scenes, all the steps we discussed earlier begin to execute in their defined order.

## Under the Hood: The Flow's Blueprint

The actual blueprint for our "Tutorial Generation Flow" is defined in a file called `flow.py`. This file is where we tell our special framework, Pocket Flow, exactly *which* steps to take and *in what order*.

Let's visualize the high-level process:

```mermaid
sequenceDiagram
    participant You as User
    participant MainPy as main.py
    participant PocketFlowFlow as PocketFlow Flow
    participant FetchRepoNode as FetchRepo (Node)
    participant CombineTutorialNode as CombineTutorial (Node)

    You->>MainPy: Run command with --repo URL
    Note over You,MainPy: "I want a tutorial for this repo!"
    MainPy->>PocketFlowFlow: Initialize and run tutorial_flow()
    Note over MainPy,PocketFlowFlow: "Okay, PocketFlow, start your engine!"
    PocketFlowFlow->>FetchRepoNode: Execute FetchRepo node
    Note over PocketFlowFlow: (First, get the code)
    FetchRepoNode-->>PocketFlowFlow: Codebase files (and project name)
    PocketFlowFlow->>PocketFlowFlow: Execute other nodes (Identify, Analyze, Order, Write)
    Note over PocketFlowFlow: (Process files, generate chapters)
    PocketFlowFlow->>CombineTutorialNode: Execute CombineTutorial node
    Note over PocketFlowFlow: (Finally, combine all chapters)
    CombineTutorialNode-->>PocketFlowFlow: Final tutorial document
    PocketFlowFlow-->>MainPy: Tutorial saved to output folder
    MainPy-->>You: Tutorial generation complete!
```

This diagram shows that you trigger `main.py`, which then tells the `PocketFlow Flow` (our "project manager") to start. The `PocketFlow Flow` then orchestrates the individual nodes like `FetchRepo` and `CombineTutorial` in sequence.

### Building the Flow with Code

In `flow.py`, we define the `create_tutorial_flow()` function. This function does two main things:
1.  It creates instances of each "node" (our individual steps, like `FetchRepo`, `IdentifyAbstractions`, etc.).
2.  It connects these nodes using a special `>>` operator, which tells Pocket Flow the order in which they should run.

Let's look at a simplified version of `flow.py`:

```python
# flow.py
from pocketflow import Flow
from nodes import (
    FetchRepo,
    IdentifyAbstractions,
    AnalyzeRelationships,
    OrderChapters,
    WriteChapters,
    CombineTutorial
)

def create_tutorial_flow():
    """Creates and returns the codebase tutorial generation flow."""

    # 1. Instantiate nodes (creating our specialized workers)
    fetch_repo = FetchRepo()
    identify_abstractions = IdentifyAbstractions(max_retries=5) # Simplified arguments
    analyze_relationships = AnalyzeRelationships(max_retries=5)
    order_chapters = OrderChapters(max_retries=5)
    write_chapters = WriteChapters(max_retries=5)
    combine_tutorial = CombineTutorial()

    # 2. Connect nodes in sequence (telling the project manager the order)
    fetch_repo >> identify_abstractions
    identify_abstractions >> analyze_relationships
    analyze_relationships >> order_chapters
    order_chapters >> write_chapters
    write_chapters >> combine_tutorial

    # 3. Create the overall flow, starting with the first step
    tutorial_flow = Flow(start=fetch_repo)

    return tutorial_flow
```

**Explanation:**

*   **`from nodes import ...`**: This line imports all the individual "worker" classes that define the logic for each step (like `FetchRepo`, `IdentifyAbstractions`, etc.). We'll dive into these in later chapters!
*   **`fetch_repo = FetchRepo()`**: Here, we create an *instance* of the `FetchRepo` node. Think of it as hiring a specific "data collector" worker. We do this for all our worker nodes.
*   **`fetch_repo >> identify_abstractions`**: This is the magic! The `>>` operator from Pocket Flow means "after `fetch_repo` finishes its job, pass its output to `identify_abstractions` and let it start." This links our workers together in a chain.
*   **`tutorial_flow = Flow(start=fetch_repo)`**: Finally, we create the complete `Flow` object, telling it where the sequence *starts* (`fetch_repo`). This `tutorial_flow` object is what `main.py` will then `run`.

## Conclusion

The "Tutorial Generation Flow" is the master plan, the blueprint, and the orchestrator behind turning raw code into a friendly tutorial. It breaks down a complex problem into a series of manageable, interconnected steps. By understanding this overall flow, you now have a high-level view of how our AI agent accomplishes its goal.

Next, we'll dive into the very first step of this flow: collecting the code. This is handled by the **[Codebase Fetcher](02_codebase_fetcher_.md)**, which is like the diligent assistant gathering all the necessary materials before any real work can begin.

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/The-Pocket/PocketFlow-Tutorial-Codebase-Knowledge/blob/c8a8ca17180ca5bd18948e05aa0d2c1920f50363/README.md), [[2]](https://github.com/The-Pocket/PocketFlow-Tutorial-Codebase-Knowledge/blob/c8a8ca17180ca5bd18948e05aa0d2c1920f50363/flow.py), [[3]](https://github.com/The-Pocket/PocketFlow-Tutorial-Codebase-Knowledge/blob/c8a8ca17180ca5bd18948e05aa0d2c1920f50363/main.py)</sup></sub>


