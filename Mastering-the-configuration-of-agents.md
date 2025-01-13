The multi_agent_config.yaml file is like a remote control for the http://crew.ai/  Ollama Multi-Agent System. It helps you decide which agents (think of them as helpful virtual assistants) are on or off, and how they work together to get things done. Whether you’re curious about tech or just want to make life easier, this guide will walk you through managing your system one step at a time.

What is multi_agent_config.yaml?

Imagine your system as a team of helpers, and the multi_agent_config.yaml file is the playbook they follow. It helps you:

Decide how the system works as a whole.

List all the helpers (agents) available.

Turn specific helpers on or off, depending on what you need.

Here’s an example of what the file looks like:

orchestration:
  multi_agent: true
  memory_store: vector_db

agents:
  - name: ollama_agent
    enabled: true

  - name: household_chores_agent
    enabled: true

  - name: diet_meal_planning_agent
    enabled: false

  - name: photo_management_agent
    enabled: false


With this file, you can pick the agents you want to use, like only keeping the household chores helper on while turning off others you don’t need right now.

Breaking Down the File

1. Orchestration Section

This part tells the system how to run:

multi_agent: Set to true if you want multiple agents to work together. Set it to false if you want just one agent at a time.

memory_store: Decides how your system remembers things. Options include:

vector_db: A smarter way to store information for quick access (great for detailed tasks).

in_memory: Keeps data temporarily while the system is running.

2. Agents Section

This part lists all your helpers. Each helper has:

name: The unique name of the agent (e.g., ollama_agent).

enabled: A true or false option that turns the agent on or off.

How to Enable or Disable Agents

Enabling an Agent

To turn on an agent, set its enabled field to true:

- name: diet_meal_planning_agent
  enabled: true


This agent will be ready to use after you restart the system.

Disabling an Agent

To turn off an agent, set its enabled field to false:

- name: photo_management_agent
  enabled: false


This agent will stop running and won’t use any resources.

Why Would You Enable or Disable Agents?

1. Save Resources

Some agents use more memory or processing power. Turning off agents you don’t need can make the system run faster.

2. Focus on What You Need

If you only care about meal planning and tracking expenses, you can turn off agents like photo management to keep things simple.

3. Debugging or Testing

When you’re working on a new agent, turning off the others can help you test it more easily.

4. Privacy

Some agents might need to use the internet (like for weather or streaming data). If you want everything to stay offline, you can turn those agents off.

How the System Reads multi_agent_config.yaml

The AgentManager in http://crew.ai/  reads your configuration file to decide which agents to activate. Here’s a simplified version of how it works:

import yaml
from agents.ollama_agent import OllamaAgent
from agents.household_chores_agent import HouseholdChoresAgent
from agents.diet_meal_planning_agent import DietMealPlanningAgent

class AgentManager:
    def __init__(self):
        # Load the configuration file
        with open("src/config/multi_agent_config.yaml", "r") as f:
            self.config = yaml.safe_load(f)
        self.active_agents = self.load_agents()

    def load_agents(self):
        agents = []
        for agent_def in self.config.get("agents", []):
            if agent_def["enabled"]:
                if agent_def["name"] == "ollama_agent":
                    agents.append(OllamaAgent())
                elif agent_def["name"] == "household_chores_agent":
                    agents.append(HouseholdChoresAgent())
                elif agent_def["name"] == "diet_meal_planning_agent":
                    agents.append(DietMealPlanningAgent())
        return agents


Key Takeaways:

The system looks for agents marked enabled: true in the multi_agent_config.yaml file.

Only enabled agents are added to the system and ready to handle tasks.

Example Configurations

Minimal Setup

For a basic system that handles general tasks and household chores:

orchestration:
  multi_agent: true
  memory_store: in_memory

agents:
  - name: ollama_agent
    enabled: true

  - name: household_chores_agent
    enabled: true

  - name: diet_meal_planning_agent
    enabled: false


Full Feature Setup

For a system with all available agents enabled:

orchestration:
  multi_agent: true
  memory_store: vector_db

agents:
  - name: ollama_agent
    enabled: true

  - name: household_chores_agent
    enabled: true

  - name: diet_meal_planning_agent
    enabled: true

  - name: photo_management_agent
    enabled: true


Tips for Success

Keep a Backup: Always save a copy of your working configuration file in case you need to revert.

Test Changes: When enabling a new agent, test it individually to make sure it works as expected.

Monitor Performance: If the system feels slow, try disabling resource-heavy agents.

Document Your Setup: Add comments to your multi_agent_config.yaml file to track why certain agents are enabled or disabled.

Example:

# Enabling photo management for organizing holiday pictures
- name: photo_management_agent
  enabled: true


Conclusion

The multi_agent_config.yaml file gives you full control over how http://crew.ai/  operates. By turning agents on or off, you can:

Customize the system to match your goals.

Optimize its performance for your hardware.

Keep things simple or expand as needed.

Whether you’re a tech enthusiast or just looking for a practical assistant, mastering this configuration file is the key to unlocking http://crew.ai/ ’s full potential. Start experimenting today and create your perfect AI setup!Let’s get started on making your http://crew.ai/  Ollama Multi-Agent System a reality. Below are the step-by-step instructions, broken into manageable stages, complete with code snippets.

Phase 1: Set Up Your Environment

Step 1: Install Prerequisites

1.1 Update Your System

Ensure your system is up to date:

sudo apt update && sudo apt upgrade -y


1.2 Install Python and Pip

Install Python 3.9+ and pip:

sudo apt install -y python3 python3-pip


Verify the installation:

python3 --version
pip --version


1.3 Install Docker

Install Docker for running Ollama:

sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker


Test Docker:

docker --version


Step 2: Clone the Repository

Pull the project from your GitHub repository:

git clone https://github.com/curlyphries/crew-ai.git
cd crew-ai


Phase 2: Install and Configure Ollama

Step 1: Pull the Ollama Image

Pull the official Ollama Docker image:

docker pull ollama/ollama


Step 2: Start the Ollama Service

Run the Ollama container:

docker run --name ollama -d -p 11434:11434 ollama/ollama


Step 3: Verify Ollama

Check if Ollama is running:

curl http://localhost:11434/api/status


You should see a JSON response confirming the service status.

Step 4: Pull Llama2 or Another Model

Download a model, such as Llama2:

docker exec -it ollama ollama pull llama2


This ensures the model is ready to process queries.

Phase 3: Set Up the Project

Step 1: Install Python Dependencies

Install the required Python packages:

pip install -r requirements.txt


Step 2: Create Configuration Files

Create a configuration file for agents and orchestrator settings.

File: src/config/multi_agent_config.yaml

orchestration:
  multi_agent: true
  memory_store: vector_db

agents:
  - name: ollama_agent
    enabled: true
  - name: search_agent
    enabled: true
  - name: file_agent
    enabled: true
  - name: data_analysis_agent
    enabled: true


Phase 4: Code the Orchestrator

The orchestrator handles incoming queries and decides which agents to use.

File: src/orchestrator/orchestrator.py

from orchestrator.agent_manager import AgentManager
from fastapi import FastAPI, Body

app = FastAPI()
agent_manager = AgentManager()

@app.post("/agent")
def handle_query(query: str = Body(..., embed=True)):
    response = agent_manager.route_query(query)
    return {"response": response}


Phase 5: Code the Agent Manager

The AgentManager loads enabled agents and delegates tasks.

File: src/orchestrator/agent_manager.py

import yaml
from agents.ollama_agent import OllamaAgent
from agents.search_agent import SearchAgent
from agents.file_agent import FileAgent
from agents.data_analysis_agent import DataAnalysisAgent

class AgentManager:
    def __init__(self):
        with open("src/config/multi_agent_config.yaml", "r") as f:
            self.config = yaml.safe_load(f)
        self.active_agents = self.load_agents()

    def load_agents(self):
        agents = []
        for agent_def in self.config.get("agents", []):
            if agent_def["enabled"]:
                if agent_def["name"] == "ollama_agent":
                    agents.append(OllamaAgent())
                elif agent_def["name"] == "search_agent":
                    agents.append(SearchAgent())
                elif agent_def["name"] == "file_agent":
                    agents.append(FileAgent())
                elif agent_def["name"] == "data_analysis_agent":
                    agents.append(DataAnalysisAgent())
        return agents

    def route_query(self, query: str) -> str:
        for agent in self.active_agents:
            if agent.can_handle(query):
                return agent.handle_query(query)
        return "No suitable agent found."


Phase 6: Code Example Agents

1. Ollama Agent

Handles basic LLM queries using the Ollama API.

File: src/agents/ollama_agent.py

import requests

class OllamaAgent:
    def can_handle(self, query: str) -> bool:
        return True  # Always available as the default agent

    def handle_query(self, query: str) -> str:
        response = requests.post(
            "http://localhost:11434/api/generate",
            json={"model": "llama2", "prompt": query}
        )
        return response.json()["text"]


2. Search Agent

Fetches and summarizes information from the web.

File: src/agents/search_agent.py

import requests

class SearchAgent:
    def can_handle(self, query: str) -> bool:
        return "search" in query.lower()

    def handle_query(self, query: str) -> str:
        # Dummy search logic
        return f"Searching for: {query}"


3. File Agent

Handles file reading and writing.

File: src/agents/file_agent.py

import os

class FileAgent:
    def can_handle(self, query: str) -> bool:
        return "file" in query.lower()

    def handle_query(self, query: str) -> str:
        if "read" in query.lower():
            return self.read_file("example.txt")
        elif "write" in query.lower():
            self.write_file("example.txt", "Hello, world!")
            return "File written successfully."

    def read_file(self, file_path: str) -> str:
        if os.path.exists(file_path):
            with open(file_path, "r") as file:
                return file.read()
        return "File not found."

    def write_file(self, file_path: str, content: str):
        with open(file_path, "w") as file:
            file.write(content)


Phase 7: Run and Test

Step 1: Start the Server

Run the FastAPI application:

uvicorn src.orchestrator.orchestrator:app --host 0.0.0.0 --port 8000


Step 2: Test the System

Use curl or Postman to send a query:

curl -X POST http://localhost:8000/agent -H "Content-Type: application/json" \
     -d '{"query": "Tell me a joke!"}'


You should receive a response processed by the Ollama Agent.

Next Steps

Add more agents (e.g., an OCR agent or a database query agent).

Enhance memory with FAISS or Weaviate for long-term recall.

Test self-reflection and parallel collaboration logic.

Would you like help implementing any specific feature or troubleshooting your setup? Let me know!