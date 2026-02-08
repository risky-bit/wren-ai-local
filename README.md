# Wren AI Local LLM Starter (Qwen + LMStudio)

This repository contains a pre-configured setup for running [Wren AI](https://getwren.ai/) entirely locally using [LMStudio](https://lmstudio.ai/) as the LLM provider. No API keys or external services required!

## Prerequisites

1.  **Docker Desktop**: Ensure Docker is installed and running.
2.  **LMStudio**: Download from [lmstudio.ai](https://lmstudio.ai/).
3.  **Wren AI Launcher**: You will need to download the launcher binary for your OS.

## Setup Instructions

### 1. LMStudio Configuration

1.  Open LMStudio and go to the **Search** tab.
2.  Download the **Qwen** model (e.g., `qwen/qwen3-4b-2507-GGUF`) and an embedding model (e.g., `nomic-embed-text-v1.5-GGUF`).
3.  Go to the **Local Server** (Developer) tab `< >`.
4.  Select your models:
    *   **Chat Model**: `qwen/qwen3-4b-2507` (or similar)
    *   **Embedding Model**: `text-embedding-nomic-embed-text-v1.5`
5.  **Start Server**: ensure port is **1234**.
6.  **IMPORTANT**: Increase the **Context Length** slider to at least **8192** (default is often 2048, which causes errors).
7.  Ensure **CORS** is enabled.

### 2. Run Wren AI

1.  Clone this repository.
2.  Copy the example environment file:
    ```bash
    cp .env.example .env
    ```
3.  Download the Wren AI launcher relevant to your OS into this directory (e.g., `wren-launcher-darwin-arm64` for Mac M1/M2).
4.  Run the launcher with the custom provider flag:
    ```bash
    ./wren-launcher-darwin-arm64 -llm-provider custom
    ```
5.  Select **"Custom"** from the menu if prompted (though the flag should skip it).
6.  Access Wren AI at [http://localhost:3000](http://localhost:3000).

## Troubleshooting

-   **"Context length exceeded"**: Increase the context window in LMStudio server settings (slider) to match `config.yaml` (8192).
-   **"Connection refused"**: Ensure LMStudio server is running on port 1234.
-   **"Model not found"**: Check the model ID in LMStudio (copy exact ID from the server logs) and update `config.yaml`.

## Configuration

This setup uses `config.yaml` to point Wren AI services to `host.docker.internal:1234` for LLM calls.
