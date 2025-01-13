<html><body>
<!--StartFragment--><html><head></head><body><h1>Interacting with Crew.ai Using Ollama and Open WebUI</h1>
<p>The <strong>Crew.ai Ollama Multi-Agent System</strong> is designed to operate locally, ensuring privacy and security. Using tools like <strong>Ollama</strong> and <strong>Open WebUI</strong>, you can easily interact with the system either via the command line or through a web-based interface. This guide walks you through both options step-by-step.</p>
<hr>
<h2><strong>Option 1: Command Line Interaction (CLI)</strong></h2>
<h3>Why Use the CLI?</h3>
<p>The Command Line Interface (CLI) is a lightweight and efficient way to interact with your system. It’s great for:</p>
<ul>
<li>Quickly testing queries.</li>
<li>Sending commands directly to agents.</li>
<li>Monitoring responses without extra interfaces.</li>
</ul>
<h3>Step-by-Step Guide</h3>
<h4>1. <strong>Install Ollama</strong></h4>
<p>Follow the official <a href="https://www.ollama.ai">Ollama Installation Guide</a> to set up Ollama locally.</p>
<p>For macOS:</p>
<pre><code class="language-bash">brew install ollama
</code></pre>
<p>For Linux (using Docker):</p>
<pre><code class="language-bash">docker pull ollama/ollama
</code></pre>
<h4>2. <strong>Start Ollama</strong></h4>
<p>For macOS:</p>
<pre><code class="language-bash">ollama serve
</code></pre>
<p>For Docker:</p>
<pre><code class="language-bash">docker run --name ollama -d -p 11434:11434 ollama/ollama
</code></pre>
<h4>3. <strong>Send a Query via CLI</strong></h4>
<p>Once Ollama is running, use the CLI to send queries:</p>
<pre><code class="language-bash">curl -X POST http://localhost:11434/api/generate \
    -H "Content-Type: application/json" \
    -d '{"model": "llama2", "prompt": "What is the weather today?"}'
</code></pre>
<p>You should see a response from the AI model.</p>
<hr>
<h2><strong>Option 2: Open WebUI Interaction</strong></h2>
<h3>Why Use Open WebUI?</h3>
<p>Open WebUI provides a user-friendly, graphical way to interact with Crew.ai. It’s perfect for:</p>
<ul>
<li>Users unfamiliar with the command line.</li>
<li>Visualizing agent responses.</li>
<li>Adjusting system settings and monitoring performance.</li>
</ul>
<h3>Step-by-Step Guide</h3>
<h4>1. <strong>Set Up Open WebUI</strong></h4>
<p>Clone the Open WebUI repository:</p>
<pre><code class="language-bash">git clone https://github.com/open-webui/open-webui.git
cd open-webui
</code></pre>
<h4>2. <strong>Install Dependencies</strong></h4>
<p>Install the required packages:</p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h4>3. <strong>Start Open WebUI</strong></h4>
<p>Run the web application:</p>
<pre><code class="language-bash">python app.py
</code></pre>
<p>Access the UI in your browser at:</p>
<pre><code>http://localhost:7860
</code></pre>
<h4>4. <strong>Connect Open WebUI to Crew.ai</strong></h4>
<p>Add a <code>webui_agent</code> to your Crew.ai system:</p>
<p><strong>File</strong>: <code>multi_agent_config.yaml</code></p>
<pre><code class="language-yaml">agents:
  - name: webui_agent
    enabled: true
</code></pre>
<p><strong>File</strong>: <code>src/agents/webui_agent.py</code></p>
<pre><code class="language-python">import requests

class WebUIAgent:
    def __init__(self):
        self.base_url = "http://localhost:7860"

    def can_handle(self, query):
        return "webui" in query.lower()

    def handle_query(self, query, session):
        payload = {"query": query}
        response = requests.post(f"{self.base_url}/api", json=payload)
        return response.json().get("result", "No response from WebUI"), session
</code></pre>
<h4>5. <strong>Test Open WebUI</strong></h4>
<p>Start the Crew.ai service:</p>
<pre><code class="language-bash">uvicorn src.main:app --host 0.0.0.0 --port 8000
</code></pre>
<p>Send a query through Open WebUI and watch the response from your agents appear in the browser interface.</p>
<hr>
<h2><strong>Comparison of CLI and WebUI</strong></h2>

Feature | Command Line Interface | Open WebUI
-- | -- | --
Ease of Use | Requires basic CLI knowledge | User-friendly
Resource Usage | Minimal | Slightly higher
Customization | Limited | Advanced options
Accessibility | Local machine only | Cross-device on network


<hr>
<h2><strong>Which Should You Use?</strong></h2>
<ul>
<li><strong>Use CLI</strong> if you want fast, direct control and minimal resource use.</li>
<li><strong>Use Open WebUI</strong> if you prefer a graphical interface or need to monitor multiple agents visually.</li>
</ul>
<hr>
<h2><strong>Next Steps</strong></h2>
<ol>
<li>Experiment with both methods to find what works best for your workflow.</li>
<li>Customize agents in <code>multi_agent_config.yaml</code> to expand functionality.</li>
<li>Share your experience and enhancements with the community!</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Interacting with Crew.ai Using Ollama and Open WebUI

The **Crew.ai Ollama Multi-Agent System** is designed to operate locally, ensuring privacy and security. Using tools like **Ollama** and **Open WebUI**, you can easily interact with the system either via the command line or through a web-based interface. This guide walks you through both options step-by-step.

---

## **Option 1: Command Line Interaction (CLI)**

### Why Use the CLI?

The Command Line Interface (CLI) is a lightweight and efficient way to interact with your system. It’s great for:

- Quickly testing queries.
- Sending commands directly to agents.
- Monitoring responses without extra interfaces.

### Step-by-Step Guide

#### 1. **Install Ollama**

Follow the official [[Ollama Installation Guide](https://www.ollama.ai/)](https://www.ollama.ai) to set up Ollama locally.

For macOS:
```bash
brew install ollama
```
For Linux (using Docker):
```bash
docker pull ollama/ollama
```

#### 2. **Start Ollama**

For macOS:
```bash
ollama serve
```
For Docker:
```bash
docker run --name ollama -d -p 11434:11434 ollama/ollama
```

#### 3. **Send a Query via CLI**

Once Ollama is running, use the CLI to send queries:
```bash
curl -X POST http://localhost:11434/api/generate \
    -H "Content-Type: application/json" \
    -d '{"model": "llama2", "prompt": "What is the weather today?"}'
```
You should see a response from the AI model.

---

## **Option 2: Open WebUI Interaction**

### Why Use Open WebUI?

Open WebUI provides a user-friendly, graphical way to interact with Crew.ai. It’s perfect for:

- Users unfamiliar with the command line.
- Visualizing agent responses.
- Adjusting system settings and monitoring performance.

### Step-by-Step Guide

#### 1. **Set Up Open WebUI**

Clone the Open WebUI repository:
```bash
git clone https://github.com/open-webui/open-webui.git
cd open-webui
```

#### 2. **Install Dependencies**

Install the required packages:
```bash
pip install -r requirements.txt
```

#### 3. **Start Open WebUI**

Run the web application:
```bash
python app.py
```
Access the UI in your browser at:
```
http://localhost:7860
```

#### 4. **Connect Open WebUI to Crew.ai**

Add a `webui_agent` to your Crew.ai system:

**File**: `multi_agent_config.yaml`
```yaml
agents:
  - name: webui_agent
    enabled: true
```

**File**: `src/agents/webui_agent.py`
```python
import requests

class WebUIAgent:
    def __init__(self):
        self.base_url = "http://localhost:7860"

    def can_handle(self, query):
        return "webui" in query.lower()

    def handle_query(self, query, session):
        payload = {"query": query}
        response = requests.post(f"{self.base_url}/api", json=payload)
        return response.json().get("result", "No response from WebUI"), session
```

#### 5. **Test Open WebUI**

Start the Crew.ai service:
```bash
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

Send a query through Open WebUI and watch the response from your agents appear in the browser interface.

---

## **Comparison of CLI and WebUI**

| Feature                  | Command Line Interface      | Open WebUI              |
|--------------------------|-----------------------------|-------------------------|
| Ease of Use             | Requires basic CLI knowledge| User-friendly           |
| Resource Usage          | Minimal                     | Slightly higher         |
| Customization           | Limited                     | Advanced options        |
| Accessibility           | Local machine only          | Cross-device on network |

---

## **Which Should You Use?**

- **Use CLI** if you want fast, direct control and minimal resource use.
- **Use Open WebUI** if you prefer a graphical interface or need to monitor multiple agents visually.

---

## **Next Steps**

1. Experiment with both methods to find what works best for your workflow.
2. Customize agents in `multi_agent_config.yaml` to expand functionality.
3. Share your experience and enhancements with the community!