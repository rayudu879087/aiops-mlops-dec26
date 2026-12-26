# proj1 — Run Llama 2 locally with Docker Compose

Runs Meta's **Llama 2 (7B)** locally using [Ollama](https://ollama.com) in Docker,
and lets you send requests to it from the terminal.

## What's inside

| Service      | What it does                                                        |
|--------------|---------------------------------------------------------------------|
| `ollama`     | Ollama server that serves the model on `http://localhost:11434`     |
| `model-pull` | One-shot job that downloads the `llama2` model, then exits          |

The model is stored in the `ollama_data` Docker volume, so it is downloaded only once.

## Prerequisites

- Docker Desktop (with Docker Compose v2)
- ~8 GB of RAM allocated to Docker (Docker Desktop → Settings → Resources)
- ~10 GB free disk space (≈2.5 GB image + ≈3.8 GB model)

## Steps

### 1. Pull the images

```bash
cd proj1
docker compose pull
```

### 2. Start the app

```bash
docker compose up -d
```

### 3. Wait for the model download to finish

```bash
docker compose logs -f model-pull
```

When you see `success`, the model is ready (press `Ctrl+C` to stop following logs).
Confirm with:

```bash
docker exec ollama ollama list
```

You should see `llama2:latest` in the list.

### 4. Send requests from the terminal

**Simple prompt (full response at once):**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "Explain what MLOps is in two sentences.",
  "stream": false
}'
```

**Streaming response (tokens arrive as they are generated):**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "Write a haiku about Kubernetes."
}'
```

**Chat-style request (with conversation history):**

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama2",
  "messages": [
    { "role": "system", "content": "You are a helpful DevOps assistant." },
    { "role": "user",   "content": "What is the difference between Docker and a VM?" }
  ],
  "stream": false
}'
```

**Print only the answer text** (needs [`jq`](https://jqlang.github.io/jq/)):

```bash
curl -s http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "What is AIOps?",
  "stream": false
}' | jq -r '.response'
```

**Interactive chat in the terminal:**

```bash
docker exec -it ollama ollama run llama2
```

Type `/bye` to exit.

### 5. Stop the app

```bash
docker compose down        # stop containers, keep the downloaded model
docker compose down -v     # stop containers AND delete the model volume
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `401 Unauthorized` when pulling the image | Run `docker logout` then `docker compose pull` again (stale Docker Hub credentials), or `docker login` |
| `short read` / `unexpected EOF` during pull | Network dropped mid-download; just re-run `docker compose pull` |
| Responses are very slow | Normal on CPU — Docker on macOS cannot use the Apple GPU. Expect a few tokens/sec |
| `model "llama2" not found` | The download hasn't finished — check `docker compose logs model-pull` |
| Container killed / out of memory | Increase Docker Desktop memory to 8 GB or more |
