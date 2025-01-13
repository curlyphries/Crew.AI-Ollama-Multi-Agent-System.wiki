# Mastering Crew.ai’s multi_agent_config.yaml: Enabling and Disabling Agents

The **multi_agent_config.yaml** file is at the heart of the Crew.ai Ollama Multi-Agent System. This file allows you to easily control which agents are enabled, disabled, and how the system orchestrates tasks between them. Whether you’re customizing the setup for personal use or optimizing for professional workflows, this guide provides everything you need to know to effectively manage your agents.

---

## **What is multi_agent_config.yaml?**

The **multi_agent_config.yaml** file is a configuration file used by Crew.ai to:

1. Define system-wide orchestration settings.
2. List agents available in your system.
3. Enable or disable specific agents based on your needs.

Here’s an example structure:

```yaml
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
```

---

## **Breaking Down the File**

### **1. Orchestration Section**

The `orchestration` block contains settings that apply across all agents:

- **`multi_agent`**: If set to `true`, the system supports dynamic collaboration between multiple agents. If `false`, only the primary agent (e.g., `ollama_agent`) will be active.
- **`memory_store`**: Specifies the memory backend used for short-term or long-term storage. Common options include:
  - `vector_db`: Uses a vector-based database like FAISS for advanced recall.
  - `in_memory`: Stores data temporarily in system memory.

### **2. Agents Section**

The `agents` block is a list of all agents in your system. Each agent has:

- **`name`**: A unique identifier for the agent (e.g., `ollama_agent`, `photo_management_agent`).
- **`enabled`**: A boolean (`true` or `false`) determining whether the agent is active.

---

## **How to Enable or Disable Agents**

### **Enabling an Agent**
To enable an agent, set its `enabled` field to `true`:

```yaml
- name: diet_meal_planning_agent
  enabled: true
```

When you restart your system, this agent will be initialized and ready to handle relevant tasks.

### **Disabling an Agent**
To disable an agent, set its `enabled` field to `false`:

```yaml
- name: photo_management_agent
  enabled: false
```

The system will skip loading this agent, freeing up resources and simplifying query handling.

---

## **Practical Use Cases for Toggling Agents**

### **1. Resource Management**
Agents that perform complex NLP or heavy computation (e.g., advanced data analysis) can consume significant memory and CPU/GPU resources. On lower-end hardware, disabling non-essential agents can improve performance.

### **2. Focused Workflow**
If you only need a specific subset of agents (e.g., meal planning and expense tracking), disabling unrelated agents like photo management or streaming recommendations keeps the interface cleaner and queries more focused.

### **3. Development and Testing**
When developing or debugging a new agent, disabling other agents can isolate potential issues and reduce system complexity during testing.

### **4. Privacy and Security**
Some agents may query external APIs (e.g., for weather or streaming data). If you prefer an entirely local setup, disable agents that rely on external sources.

---

## **Configuring AgentManager to Respect multi_agent_config.yaml**

The `AgentManager` class in your system reads the configuration file to decide which agents to initialize. Here’s how it works:

```python
import yaml
from agents.ollama_agent import OllamaAgent
from agents.household_chores_agent import HouseholdChoresAgent
from agents.diet_meal_planning_agent import DietMealPlanningAgent
from agents.photo_management_agent import PhotoManagementAgent

class AgentManager:
    def __init__(self):
        # Load configuration file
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
                elif agent_def["name"] == "photo_management_agent":
                    agents.append(PhotoManagementAgent())
        return agents

    def route_query(self, query: str, session: dict) -> dict:
        for agent in self.active_agents:
            if agent.can_handle(query):
                response, updated_session = agent.handle_query(query, session)
                return {"response": response, "session": updated_session}
        return {"response": "No suitable agent found.", "session": session}
```

### **Key Points**
- The **`load_agents`** method reads the `agents` block in the config file.
- For each agent marked `enabled: true`, it initializes the corresponding class and adds it to `self.active_agents`.
- Disabled agents are skipped, ensuring they don’t consume resources.

---

## **Example Configurations**

### **Minimal Configuration**
For a lightweight setup focusing on LLM-based responses and household chore management:

```yaml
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

  - name: photo_management_agent
    enabled: false
```

### **Full Configuration**
To enable all agents for a feature-rich experience:

```yaml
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
```

---

## **Tips for Managing Agents**

1. **Document Changes**: Use comments or version control to track changes to the configuration file.
   ```yaml
   # Enabling photo management for a new project
   - name: photo_management_agent
     enabled: true
   ```

2. **Test Incrementally**: When enabling new agents, test them individually to ensure they work as expected without conflicts.

3. **Monitor Performance**: If you notice slowdowns, check resource usage and consider disabling non-critical agents.

4. **Back Up Your Config**: Keep a backup of working configurations to quickly revert if needed.

---

## **Conclusion**

The **multi_agent_config.yaml** file is your gateway to customizing Crew.ai. By toggling agents on or off, you can:

- Tailor the system to your unique needs.
- Optimize performance for your hardware.
- Maintain a clean, focused AI environment.

Whether you’re a home user managing daily tasks or a professional seeking advanced automation, mastering this configuration file empowers you to get the most out of Crew.ai. Start customizing today and unlock the full potential of your multi-agent system!

