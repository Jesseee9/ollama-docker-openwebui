# ollama-docker-openwebui
# Local AI Setup with Ollama + OpenWebUI (Docker)

## Overview
This project documents my first hands-on setup of a local AI environment using Ollama and OpenWebUI, containerized with Docker.  
The goal was to understand how containers work in practice and to run an AI model locally without relying on cloud services.

This setup allows interaction with AI models entirely through a browser-based UI while Docker manages the underlying services.

---

## Tech Stack
- **Operating System:** Windows
- **Shell:** PowerShell
- **Container Platform:** Docker Desktop
- **AI Runtime:** Ollama
- **Web Interface:** OpenWebUI
- **Browser:** Any modern web browser (Chrome, Edge, etc.)

---

## Architecture
- Docker runs containers for:
  - Ollama (AI model backend)
  - OpenWebUI (frontend interface)
- Ollama exposes a local API inside Docker
- OpenWebUI connects to Ollama and provides a browser-based chat interface
- The user interacts only with OpenWebUI via the browser

High-level flow: Browser → OpenWebUI → Ollama → AI Model
---

## Setup Process

### 1. Install Prerequisites
- Install Docker Desktop for Windows
- Ensure Docker is running
- Use PowerShell as the command-line interface

---

### 2. Run Ollama in Docker
Example command used in PowerShell:
```powershell
docker run -d `
  --name ollama `
  -p 11434:11434 `
  ollama/ollama
This starts the Ollama service inside a Docker container and exposes it locally.
3. Run OpenWebUI in Docker

Example command used:
docker run -d `
  --name openwebui `
  -p 3000:8080 `
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 `
  ghcr.io/open-webui/open-webui:main
This launches the OpenWebUI container and connects it to the Ollama backend.

⸻

4. Access the UI
	•	Open a browser
	•	Navigate to:
http://localhost:3000
All AI interactions happen through OpenWebUI

⸻

Docker Usage Notes
	•	Containers can be started or stopped directly from Docker Desktop
	•	The Play (▶️) button in Docker Desktop starts the container
	•	The browser UI works as long as both containers are running
	•	No need to rerun commands unless containers are removed
What I Learned
	•	Docker containers are lightweight and practical, not just theoretical
	•	You don’t need to “master Docker” before using it
	•	Containers act as isolated environments that simplify setup
	•	OpenWebUI abstracts the AI interaction, making the system user-friendly
	•	Documentation is critical for remembering setups later

⸻

Why This Matters
	•	Demonstrates practical container usage, not just theory
	•	Shows ability to self-host tools locally
	•	Reinforces understanding of client-server architecture
	•	Provides a reusable reference for future projects
	•	Strong foundation for cloud, DevOps, and AI-related roles.
This setup runs locally and does not expose services to the public internet.

