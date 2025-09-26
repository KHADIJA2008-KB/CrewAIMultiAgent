Multiagent Crew 🚀

This is my Multiagent Crew project, built on top of CrewAI
.
I’m using it as a starting point for experimenting with multi-agent systems — letting different AI agents team up and tackle tasks together.

The idea is simple: instead of one big model doing everything, each agent has its own role, and together they collaborate to get smarter, faster results.

⚙️ Installation

Make sure you have Python 3.10 – 3.13 installed.
This project uses uv
 for dependency management, which keeps setup smooth and lightweight.

If you don’t have uv yet, install it:

```bash
pip install uv
```

Move into the project folder and install dependencies:

```bash
crewai install
```
That’s it — your environment is ready.

🛠️ Customization

Here’s how you can make it your own:

Add your API key(s) inside a .env file (e.g., OPENAI_API_KEY or GOOGLE_API_KEY if you’re using Gemini).

Define your agents in:
```bash
src/multiagent/config/agents.yaml

```
Define the tasks they should perform in:
```bash
src/multiagent/config/tasks.yaml

```
Adjust the main logic in:
```bash
src/multiagent/crew.py
src/multiagent/main.py

```
This is where you can plug in new roles, tools, or custom logic for your agents.

▶️ Running the Crew

From the root of the project, just run:
```bash
crewai run

```
By default, it will spin up your crew and (as an example) generate a report.md with research about LLMs.

👥 How the Crew Works

Each agent has its own role, goals, and tools.
They collaborate on tasks (defined in config/tasks.yaml), and their behaviors are configured in config/agents.yaml.

Think of it as your own little AI team:

- one agent researches,

- another analyzes,

- another organizes results,

- and together they produce something better than a single agent would.

💬 Support
If you’re curious about CrewAI or multi-agent setups, here are a few places worth checking out:

 Visit
- [documentation](https://docs.crewai.com)
- [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Chat with docs](https://chatg.pt/DWjSBZn)

✨ This is just the beginning — I’ll keep tweaking and experimenting to see how far I can push multi-agent collaboration.
