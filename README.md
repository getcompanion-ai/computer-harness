# computer-harness

<img width=auto height=auto alt="Gemini_Generated_Image_d10lsxd10lsxd10l" src="https://github.com/user-attachments/assets/2f422d7e-0e17-4106-826a-0516f1edc828" />

Run the Agent Computer sandbox locally. Gives you a full desktop environment with Claude, Codex, and OpenCode agents accessible through a browser UI.

## Quick start

```bash
# Set your API keys
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."

# Run it
nix run github:AgentComputerAI/computer-harness
```

Or without Nix:

```bash
docker run --rm -it \
  -p 8080:8080 -p 6080:6080 -p 2222:2222 \
  -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
  ghcr.io/AgentComputerAI/computer-harness:latest
```

## Ports

| Port | Service |
|------|---------|
| 8080 | Agent UI - browser-based agent interface |
| 6080 | VNC - live desktop view via noVNC |
| 2222 | SSH - `ssh -p 2222 node@localhost` |

## Configuration

Override ports with environment variables:

```bash
COMPUTER_UI_PORT=9090 COMPUTER_VNC_PORT=9091 nix run github:AgentComputerAI/computer-harness
```

Pass extra Docker flags through:

```bash
nix run github:AgentComputerAI/computer-harness -- -v /path/to/workspace:/home/node/workspace
```

Pass extra env vars:

```bash
COMPUTER_ENV="-e GITHUB_TOKEN=$GITHUB_TOKEN" nix run github:AgentComputerAI/computer-harness
```
