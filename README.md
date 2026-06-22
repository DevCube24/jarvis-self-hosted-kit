# 🤖 Jarvis Self-Hosted Kit

Run your own autonomous AI engineer for free on your local hardware. No credits required.

## 📦 Quick Start

1. **Clone this repo:**
   ```bash
   git clone https://github.com/DevCube24/jarvis-self-hosted-kit.git
   cd jarvis-self-hosted-kit
   ```

2. **Run with Docker Compose:**
   ```bash
   docker-compose up -d
   ```

3. **Access Interfaces:**
   - **Open WebUI (ChatGPT-like):** http://localhost:3000
   - **Ollama API:** http://localhost:11434

## 🛠 Included Tools

- **Ollama:** The brain. Runs Llama 3, Mistral, and more locally.
- **Open WebUI:** A clean web interface for interacting with your local models.
- **Aider (Recommended):** Command-line AI pair programmer. Connect it to your local Ollama.

## 🚀 Next Steps

- [ ] Pull Llama 3: `docker exec -it ollama ollama run llama3`
- [ ] Configure Aider to use your local endpoint.
- [ ] (Coming Soon) Dify template for autonomous research agents.