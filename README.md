# Workspace MCP (Model Context Protocol) 🌐

This repository provides a robust suite of scripts to initialize, configure, and maintain a Google Cloud Platform (GCP) environment optimized for hosting and authorizing **Model Context Protocol (MCP)** servers. It bridges Google Workspace APIs (Gmail, Drive, Calendar, People, Chat) and MCP-compatible clients like the Gemini CLI, allowing models to seamlessly interact with your enterprise and personal productivity data.

---

## 🏗️ Architecture Overview

The system configures and coordinates the following layers:

```mermaid
graph TD
    Client[MCP Client: Gemini CLI / Cursor / Claude Code] -->|MCP Protocol| Servers[MCP Servers: GCP Hosted]
    Servers -->|Authorized API Calls| Workspace[Google Workspace APIs]
    gcloud[gcloud CLI & ADC] -->|Secures & Authenticates| Client
    gcloud -->|Authorizes| Servers
```

1. **MCP Client (e.g., Gemini CLI / Cursor / Claude Code):** Connects to GCP-hosted MCP servers to discover and invoke tools.
2. **MCP Servers (GCP Hosted):** Exposes Google Workspace tools conforming to the official MCP specification.
3. **Google Workspace APIs:** Backend services that perform actual email, document, calendar, or contact operations.
4. **Identity & Auth (gcloud/ADC):** Application Default Credentials (ADC) and Google OAuth secure local tool execution and cloud resource access.

---

## 🛠️ Script Reference

The workspace includes a suite of utility scripts designed to manage the configuration, environment state, and authentication lifecycle:

| Script | Mode | Description |
| :--- | :--- | :--- |
| `init.sh` | Executed | Initializes the environment, activates GCP APIs (both Core and MCP wrappers), and configures ADC. |
| `set_env.sh` | Executed | Syncs local environment variables in `.env` with the active `gcloud` configuration. |
| `set_adc.sh` | **Sourced** | Performs health-checks and refreshes Application Default Credentials (ADC). |
| `mcp_setup.sh` | Executed | Prints CLI commands and authorization steps for initializing MCP services. |
| `save_oauth.sh` | Executed | Securely caches standard OAuth client details under your user's home directory. |

### Detailed Script Details

#### 1. `init.sh` 🚀
The central initialization script for first-time setup or configuration overhauls.
- **Project Setup:** Loads your GCP Project ID (caching to `~/project_id.txt` for future runs) and configures `gcloud`.
- **API Activation:** Enables both the core Workspace APIs and the corresponding MCP-wrapped APIs in GCP:
  - **Core APIs:** `gmail.googleapis.com`, `drive.googleapis.com`, `calendar-json.googleapis.com`, `chat.googleapis.com`, `people.googleapis.com`
  - **MCP Wrapper APIs:** `calendarmcp.googleapis.com`, `chatmcp.googleapis.com`, `drivemcp.googleapis.com`, `gmailmcp.googleapis.com`
- **State Management:** Generates the default local `.env` configuration.
- **ADC Check:** Inspects and prompts for Application Default Credentials (ADC) login if missing or expired.

#### 2. `set_env.sh` 🔄
Refreshes and syncs local environment state.
- Automatically reads the currently active `gcloud` project.
- Re-generates the local `.env` configuration with:
  ```env
  GOOGLE_GENAI_USE_VERTEXAI=true
  GOOGLE_CLOUD_PROJECT=[YOUR_PROJECT_ID]
  GOOGLE_CLOUD_LOCATION=us-central1
  GENAI_MODEL="gemini-2.5-flash"
  ```
- Displays current active cloud accounts and auth states.

#### 3. `set_adc.sh` 🔑
Ensures authentication tokens are active for local application code and development tasks.
> [!IMPORTANT]
> This script must be **sourced** rather than executed directly to export environment variables to your active shell session.
```bash
source ./set_adc.sh
```
- Validates standard `gcloud` login.
- Validates Application Default Credentials (ADC) for local client authentication.

#### 4. `save_oauth.sh` 💾
A helper script to securely cache standard OAuth client information (`Project ID`, `Client ID`, `Client Secret`) under your user's home directory (`~/`) for reuse across sessions or script updates.

#### 5. `mcp_setup.sh` 🔌
Provides ready-to-run CLI commands and authorization steps for initializing MCP services inside your terminal client.
- Displays auth strings for `calendar`, `chat`, `drive`, `gmail`, and `people`.
- Explains how to verify that all tools are successfully loaded via `/mcp list`.

---

## 🚦 Getting Started

Follow these steps to set up your MCP workspace:

### Step 1: Initialize the Environment
Run the main initializer:
```bash
./init.sh
```
*Note: If you have run this before, it will reuse the Project ID cached in `~/project_id.txt`.*

### Step 2: Authenticate and Configure ADC
Source the credential helper to ensure your active terminal has valid GCP tokens:
```bash
source ./set_adc.sh
```

### Step 3: Authorize MCP Services
Execute the setup script to print and follow instructions for registering individual MCP servers:
```bash
./mcp_setup.sh
```

### Step 4: Refresh & Verify
Confirm that your local environment is correctly synced and authenticated:
```bash
./set_env.sh
```

---

## ❓ Troubleshooting & Tips

### ⚠️ Authentication / Authorization Failures (401/403)
If you encounter permission errors or invalid credential exceptions while invoking tools, your ADC token may have expired.
**Solution:**
```bash
source ./set_adc.sh
```
This forces a quick health-check and launches a browser sign-in flow if needed.

### 🔍 Unenabled API Errors
If a newly added service fails with an "API not enabled" exception, update `init.sh` to include the required GCP APIs and run:
```bash
./init.sh
```
