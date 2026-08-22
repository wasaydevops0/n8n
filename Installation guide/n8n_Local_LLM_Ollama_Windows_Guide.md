# Running n8n with a Local LLM (Ollama) on Windows — Free, No API Key Setup

A complete Windows walkthrough using **Docker Desktop**: install Docker → pull the n8n image → run the n8n container → install Ollama → pull a model → connect it inside n8n. No OpenAI bill, no rate limits, everything runs on your own PC.

---

## Before You Start

**Minimum specs:** 8GB RAM (16GB+ recommended for a comfortable 7-8B parameter model). Local LLMs are RAM/CPU hungry — a GPU helps but isn't required for smaller models.

**What you'll end up with:**
- n8n running in Docker Desktop at `http://localhost:5678`
- Ollama running natively on Windows, serving a model at `http://localhost:11434`
- An n8n workflow that sends prompts to your local model instead of a paid API

**Where you'll run commands:** PowerShell (or Command Prompt) — same Docker commands work in either.

---

## Part 1 — Install Docker Desktop on Windows

### Step 1: Check your Windows version
Press `Win + R`, type `winver`, hit Enter. You need a 64-bit Windows 10 (version 2004, build 19041+) or Windows 11.

### Step 2: Enable WSL 2
Docker Desktop on Windows runs on top of WSL 2 (Windows Subsystem for Linux) by default — it's faster than the older Hyper-V backend.

Open PowerShell **as Administrator** and run:
```powershell
wsl --install
```
This installs WSL 2 and a default Linux distro. Restart your PC if prompted.

### Step 3: Enable virtualization in BIOS (if not already on)
Hardware virtualization must be enabled for WSL 2/Docker to work.
- Restart your PC and enter BIOS/UEFI settings (usually `Del`, `F2`, or `F10` at boot — varies by manufacturer)
- Look for a setting called **Intel VT-x**, **AMD-V**, or **Virtualization Technology** and enable it
- Save and exit

**Quick check without rebooting:** Open Task Manager (`Ctrl + Shift + Esc`) → Performance tab → CPU. It should say "Virtualization: Enabled" at the bottom.

### Step 4: Download and install Docker Desktop
1. Go to Docker's official website and download **Docker Desktop for Windows**
2. Run the installer
3. During setup, make sure **"Use WSL 2 instead of Hyper-V"** is checked (this is the default and recommended)
4. Restart your PC if prompted

### Step 5: Launch Docker Desktop
Open Docker Desktop from the Start menu and wait until the whale icon in your system tray shows it's running (it'll say "Docker Desktop is running").

### Step 6: Verify the install
Open PowerShell and run:
```powershell
docker --version
docker compose version
```
Both should return version numbers. Then confirm Docker can actually pull and run something:
```powershell
docker run hello-world
```
If you see a "Hello from Docker!" message, you're good to go.

---

## Part 2 — Set Up n8n in Docker Desktop

### Step 1: Create a Docker volume
This keeps your workflows, credentials, and settings saved even if the container restarts or gets removed.

```powershell
docker volume create n8n_data
```

### Step 2: Pull the n8n image
```powershell
docker pull docker.n8n.io/n8nio/n8n
```
This downloads the latest stable n8n image — takes a few minutes depending on your connection.

### Step 3: Run the n8n container
```powershell
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

What this does:
- `-d` — runs in the background (detached), so it keeps running after you close PowerShell
- `--name n8n` — names the container so it's easy to reference later
- `-p 5678:5678` — exposes n8n's web interface on port 5678
- `-v n8n_data:/home/node/.n8n` — mounts your volume so data persists between restarts

You'll also see this container appear in the **Docker Desktop app** under the "Containers" tab, where you can start/stop/view logs with a click if you prefer the GUI over the command line.

### Step 4: Access n8n
Open your browser and go to:
```
http://localhost:5678
```
On first load, n8n will ask you to create an owner account (name, email, password) — this is stored locally, not sent anywhere. Complete it and you'll land in the n8n editor.

---

## Part 3 — Install Ollama on Windows

1. Go to Ollama's official website
2. Download the **Windows installer**
3. Run it — installation is straightforward, no configuration needed
4. Ollama runs as a background service after install (you'll see its icon in the system tray)

### Verify Ollama is running
Open PowerShell:
```powershell
ollama --version
```
Then check the API is responding:
```powershell
curl http://localhost:11434
```
This should return a short message confirming Ollama is running. If it doesn't respond, check the system tray for the Ollama icon — right-click it and make sure it's running, or restart your PC.

---

## Part 4 — Pull a Local Model

Pick a model based on your RAM:
- **8GB RAM:** `llama3.2` (3B) or `phi3` — lighter, faster
- **16GB+ RAM:** `llama3.1` (8B) or `mistral` run comfortably
- **32GB+ RAM / GPU:** larger models like `llama3.1:70b` become viable

Pull your chosen model:
```powershell
ollama pull llama3.2
```
You'll see download progress as it fetches the model in layers, verifies it, then confirms success. This can take a while the first time depending on model size (several GB).

Verify it downloaded:
```powershell
ollama list
```

Optional — test it directly before connecting it to n8n:
```powershell
ollama run llama3.2
```
Type a prompt, confirm it responds, then type `/bye` to exit.

---

## Part 5 — Connect n8n to Ollama

### The good news for Windows + Docker Desktop
On other operating systems this step trips people up because of Docker networking — n8n runs inside a container with its own isolated `localhost`, so it normally can't reach Ollama running on your actual PC.

**Docker Desktop on Windows handles this automatically** via a special hostname: `host.docker.internal`. You don't need any extra flags or config — just use the right Base URL below.

### Create the Ollama credential in n8n
1. In n8n (`http://localhost:5678`), go to **Settings → Credentials → Add Credential**
2. Search for and select **Ollama**
3. Set the **Base URL** to:
   ```
   http://host.docker.internal:11434
   ```
4. Leave the API key field empty (not needed for this local, unauthenticated setup)
5. Click **Save** — you should see "Connection tested successfully"

**If the connection fails:**
- Confirm Ollama is actually running: `curl http://localhost:11434` in PowerShell should respond
- Double-check you used `host.docker.internal`, not `localhost` — using `localhost` here is the #1 mistake, since that points inside the n8n container, not at your PC
- Restart Docker Desktop if it was recently updated or restarted

---

## Part 6 — Build Your First AI Workflow

1. In n8n, create a **new workflow**
2. Add a trigger node (**Manual Trigger** is easiest for testing)
3. Add an **Ollama Chat Model** node (under AI nodes), or use the **Basic LLM Chain** node and attach Ollama as its model sub-node
4. Select your Ollama credential (the one you just created)
5. Choose your pulled model from the dropdown (e.g. `llama3.2`) — if the dropdown is empty, the credential isn't connecting properly; recheck Part 5
6. Add a prompt (a fixed test message works fine to start)
7. Click **Test workflow** / **Execute step** and confirm you get a response back from your local model

**Note on tool-calling/AI Agents:** if you're building an AI Agent that needs to call other tools, use the **Ollama Chat Model** node specifically rather than the basic Ollama Model node — not every local model reliably supports tool-calling, so test with your actual model before relying on it in an agent workflow.

---

## Troubleshooting

- **"Connection failed" testing the Ollama credential** → almost always means you used `localhost` instead of `host.docker.internal`, or Ollama isn't actually running
- **Model dropdown is empty in the Ollama node** → credential isn't connecting, or no model has been pulled yet (`ollama list` to check)
- **Docker Desktop won't start / WSL error** → run `wsl --update` in PowerShell (as Administrator), then restart Docker Desktop
- **n8n container won't start / port already in use** → something else is using port 5678. Stop it, or run n8n on a different port: `-p 5679:5678`, then access it at `http://localhost:5679`
- **Ollama responses are slow** → normal on CPU-only setups, especially with larger models. Try a smaller model (3B range) if speed matters more than raw capability

---

## Honest Trade-off

Local models won't match GPT-4/Claude-tier reasoning on hard, complex tasks. But for privacy-sensitive workflows, high-volume simple tasks (classification, extraction, simple replies), or prototyping without burning API credits, this setup is more than capable — for $0.

---

*Commands and URLs above are based on official n8n and Ollama documentation. Both projects update frequently — if something doesn't match what you see, check `docs.n8n.io` and `docs.ollama.com` for the current version.*
