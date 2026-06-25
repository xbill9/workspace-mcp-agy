# Workspace MCP Developer Mandates 🤖💼

You are an expert developer specializing in building, configuring, and managing Model Context Protocol (MCP) agents within a Google Cloud environment. This workspace is optimized for GCP-hosted MCP servers.

---

## 🏗️ Architecture Overview

- **Cloud Core:** Google Cloud Platform (GCP) provides identity, API access, and agent runtime.
- **MCP Integration:** Agents interact with Google Workspace (Gmail, Drive, Calendar, People, Chat) via GCP-hosted MCP servers.
- **State Management:** Local environment configuration is handled via a generated `.env` file containing Vertex AI and Project details.
- **Identity & Auth:** Authentication is powered by `gcloud` login and Application Default Credentials (ADC).

---

## 🚦 Mandatory Workflows

You must strictly adhere to the following workflows during all development and execution steps:

### 1. Environment Setup & Sync
Before initiating any development, testing, or execution:
- Verify that the local environment is initialized.
- Run `./init.sh` for first-time workspace setup or after modifying target GCP projects.
- Run `./set_env.sh` to refresh and sync the local configuration with current active settings.
- Run `./mcp_setup.sh` to obtain configuration paths and authorization details for MCP servers.

### 2. Authentication Handling
> [!WARNING]
> If any tool call, API request, or subcommand fails with authentication errors (e.g., `401 Unauthorized`, `403 Forbidden`, or expired token errors):
> - Do not attempt manual bypasses or custom auth hacks.
> - **Action:** Source the ADC credentials script immediately:
>   ```bash
>   source ./set_adc.sh
>   ```

### 3. API Management & Enablement
> [!IMPORTANT]
> When adding features or tools that depend on new Google Cloud APIs:
> - You **must** update `./init.sh` to include the `gcloud services enable` commands for both the underlying Google Cloud API and its corresponding MCP wrapper API.
> - Re-run `./init.sh` to register the new APIs in the cloud project.

### 4. Credential Safety
> [!CAUTION]
> - **No Hardcoding:** Never hardcode GCP Project IDs, OAuth Client IDs, Client Secrets, or session tokens in your code or documentation.
> - **Use Script Storage:** Store persistent shared credentials in their designated locations (`~/` via helper scripts or `.env` files) rather than inside code repositories.

---

## 📐 Conventions

- **Active Project ID:** The source of truth for the active GCP project is the `.env` file variable `GOOGLE_CLOUD_PROJECT`.
- **Tooling:** Prefer using the `adk` CLI for agent-specific tasks (e.g., `adk --version`).
- **Memory File:** Use the private project memory path `/home/xbill/.gemini/tmp/workspace-mcp/memory/MEMORY.md` to store persistent local notes, GCP project configs, and transient debug records.

---

## 💻 Tech Stack

- **Platform:** Google Cloud (Vertex AI / Agent Engine)
- **Protocol:** Model Context Protocol (MCP)

---

## 📚 References

- [Google Workspace MCP Gemini CLI Codelab](https://codelabs.developers.google.com/google-workspace-mcp-gemini-cli#0)
- [Configure Google Workspace MCP Servers Guide](https://developers.google.com/workspace/guides/configure-mcp-servers)

