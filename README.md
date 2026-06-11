# Prepare Workshop helper tools and environment

## 1. Needed software
You'll need on your machine:

- **Java 25** (`java -version` should report 25)
- **Docker Desktop** / **OrbStack** (or Docker Engine + Compose v2)
- **Git**
- **~10 GB free disk space** for the embedding model and container images
- **Python 3.10+** (ONLY for running eval scripts)

If you don't have the Java 25 OpenJDK yet, [sdkman](https://sdkman.io/) is the fastest install on macOS/Linux. On Windows, download a OpenJDK build from for example [Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download) or [Azul](https://www.azul.com/downloads/?package=jdk#zulu).

The Python version can be downloaded on macOS with [Homebrew](https://brew.sh/) (`brew install python@3.10`) or from the [official Python website](https://www.python.org/downloads/) on Windows.

## 2. Clone the workshop pre-requisites repo

``` shell
git clone https://github.com/Sus4nne/workshop-agents-pre.git
cd workshop-agents-pre
```

## 3. Spin up supporting services with Docker Compose
### Run pipeline stack
Use the Docker Compose file in the root of the repo to run the backend together with Milvus and Ollama:
``` shell
docker compose -f docker/rag/docker-compose.yaml up -d
```

### Run the observability container
The observability module enables you to use observability tooling like the Grafana stack. With this compose file you can run an all-in-one container for this purpose.
``` shell
docker compose -f docker/observability/docker-compose.yaml up -d
```

### Verify services are running
Check in your Docker Desktop / OrbStack dashboard or run:
``` shell
docker compose -f docker/rag/docker-compose.yaml ps
```

- Attu GUI: `http://localhost:8008`
- Docling API: `http://localhost:5001`
- Ollama API: `http://localhost:11434`
- Grafana UI: `http://localhost:3000` (no login required)

### Stopping services
To stop the services, run:
``` shell
docker compose -f docker/rag/docker-compose.yaml down
docker compose -f docker/observability/docker-compose.yaml down
```

## 4. Pull the embedding model in Ollama
Make sure you have the Ollama container running. Pull the embedding model:
``` shell
docker exec rag-ollama ollama pull bge-m3
```

> ⚠️ Downloading the model may take a while (several GBs), but it only needs to be done once.

This model will be used for both ingestion and query embedding, so it's crucial to have it ready before running the backend.
It is a multilingual embedding model that works well for English and Dutch, which is perfect for our use case.

## 5. API keys
### Get a Cohere API key (free trial available)
The backend uses Cohere's Rerank model for re-ranking. You can sign up for a free trial API key at [Cohere's website](https://dashboard.cohere.com/welcome/register).
Safe the API key for later, you'll need to add it to the backend configuration.

### API keys for LLM API
AI agents need access to an LLM API. We will use Azure Foundry's AI services. You have two options:

- **Use the shared workshop key** — We'll drop a temporary Azure Foundry key into the chat at the start. No signup required. The key will be revoked immediately after the workshop.
- **Use your own** — if you have enterprise restrictions or simply prefer to use your own quota: bring your own Azure OpenAI key or even from another provider or local instance. 

> ⚠️ Langchain4J supports multiple providers, so if you have an OpenAI or Anthropic key instead, you can use that as well. This requires a code change in the chat model beans.

## 6. Prepare Eval environment (MLflow)
For the evaluation part of the workshop, we'll be using MLflow to track and compare runs.
### Prepare installation MLflow
```shell
cd eval

# Create venv (Python 3.10 or 3.11 both work)
python3 -m venv .venv

# Activate
source .venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Verify installation
mlflow --version
```

### Run MLflow
```shell
cd eval
source .venv/bin/activate
mlflow ui
```
This will start the MLflow tracking server at `http://localhost:5000`.