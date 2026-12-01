# Model Context Protocol (MCP) Servers & Integration Guide

A comprehensive collection of custom **Model Context Protocol (MCP)** servers built with **TypeScript**, **Node.js (ES Modules)**, **Express**, and **MongoDB**, along with step-by-step setup guides for **Claude Desktop** and **Visual Studio Code (GitHub Copilot Agent Mode)**.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture & STDIO Transport](#architecture--stdio-transport)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Projects Overview](#projects-overview)
  - [02-primer-mcp](#1-02-primer-mcp-first-mcp-server)
  - [03-calculadora-mcp](#2-03-calculadora-mcp-math-calculator)
  - [04-monedas-mcp](#3-04-monedas-mcp-currency-exchange-api)
  - [05-tiempo-mcp](#4-05-tiempo-mcp-weather--rainfall-api)
  - [aprender-node](#5-aprender-node-projects-rest-api)
  - [07-proyectos-mcp](#6-07-proyectos-mcp-projects-mcp-server)
- [Testing with MCP Inspector](#testing-with-mcp-inspector)
- [Client Integration Configuration](#client-integration-configuration)
  - [Claude Desktop Integration](#claude-desktop-integration)
  - [VS Code & GitHub Copilot Integration](#vs-code--github-copilot-integration)
  - [Docker MCP Gateway (SSE Transport)](#docker-mcp-gateway-sse-transport)
- [Git & Security (.gitignore)](#git--security-gitignore)
- [Troubleshooting](#troubleshooting)
- [Disclaimer & Acknowledgments](#-disclaimer--acknowledgments)

---

## 💡 Overview

The **Model Context Protocol (MCP)** is an open standard developed by Anthropic that acts as a universal bridge ("USB-C for AI") connecting Large Language Models (LLMs) with local tools, external APIs, databases, and filesystem resources.

This repository demonstrates how to build MCP servers from scratch using the `@modelcontextprotocol/sdk` and **Zod** schema validation, as well as how to integrate them into production AI clients.

---

## 🏗️ Architecture & STDIO Transport

Local MCP servers communicate with AI client hosts via standard input/output (**STDIO**) streams using JSON-RPC messages.

```text
+------------------------------------+          STDIO (JSON-RPC)          +-----------------------------------+
|      AI Client Host                | <================================> |       Local MCP Server            |
|  (Claude Desktop / VS Code Agent)  |                                    | (Node.js / TypeScript / Docker)   |
+------------------------------------+                                    +-----------------------------------+
```

---

## 📁 Repository Structure

```text
.
├── 02-primer-mcp/          # Intro TS server with multiplication tool
├── 03-calculadora-mcp/     # Math operations server (Addition & Multiplication)
├── 04-monedas-mcp/         # Real-time Currency Exchange & Conversion MCP Server
├── 05-tiempo-mcp/          # Weather & Rainfall Forecast MCP Server (Open-Meteo)
├── aprender-node/          # REST API backend (Express + MongoDB) for Projects
├── 07-proyectos-mcp/       # Full CRUD & Image Retrieval MCP Server for Projects API
├── .gitignore              # Git ignore rules for node_modules and env files
└── README.md               # Main project documentation
```

---

## ⚙️ Prerequisites

Ensure you have the following installed on your machine:

- **Node.js** (v18.0.0 or higher) with `npm` and `npx`
- **TypeScript** (installed globally or locally via `npm`):
  ```bash
  npm install -g typescript
  ```
- **MongoDB** (Local instance running at `mongodb://localhost:27017` for `aprender-node`)
- **Claude Desktop** and/or **Visual Studio Code** (with **GitHub Copilot** extension enabled)

---

## 🚀 Projects Overview

### 1. `02-primer-mcp`: First MCP Server
- **Language:** TypeScript
- **Description:** Basic MCP server setting up the `@modelcontextprotocol/sdk` with a single multiplication tool using `StdioServerTransport` and `Zod`.

### 2. `03-calculadora-mcp`: Math Calculator
- **Language:** TypeScript
- **Description:** Multi-tool math calculator featuring `sumar` (addition) and `multiplicar` (multiplication) registered under a unified MCP server instance.

### 3. `04-monedas-mcp`: Currency Exchange API
- **Language:** JavaScript (ES Modules)
- **Description:** Connects to external currency rate APIs to fetch real-time conversion rates (`valor_monedas`) and calculate cross-currency conversions (`conversion_tipo_cambio`).

### 4. `05-tiempo-mcp`: Weather & Rainfall API
- **Language:** JavaScript (ES Modules)
- **Description:** Uses Open-Meteo Geocoding and Weather APIs to resolve city names into coordinates and return live temperature, humidity, wind, and precipitation data.

### 5. `aprender-node`: Projects REST API
- **Language:** Node.js (Express + Mongoose)
- **Description:** Full RESTful backend with endpoints for creating, listing, updating, deleting projects, and uploading images via **Multer** into MongoDB (`db_proyectos`).

### 6. `07-proyectos-mcp`: Projects MCP Server
- **Language:** JavaScript (ES Modules)
- **Description:** Wraps all REST API endpoints from `aprender-node` into 6 native MCP tools, allowing AI agents to perform CRUD operations and render Base64 images directly inside the chat interface.

---

## 🔍 Testing with MCP Inspector

Before registering servers in AI clients, test them interactively using the official **MCP Inspector**:

1. Compile TypeScript servers (if applicable):
   ```bash
   tsc
   ```
2. Run MCP Inspector inside the server directory:
   ```bash
   npx @modelcontextprotocol/inspector
   ```
3. Open the web interface, set **Transport Type** to `STDIO`, **Command** to `node`, and **Arguments** to `main.js`. Click **Connect** to inspect registered tools.

---

## 💻 Client Integration Configuration

### Claude Desktop Integration

Locate your `claude_desktop_config.json` file:
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

Add your servers to the `"mcpServers"` object (escape backslashes `\\` on Windows):

```json
{
  "mcpServers": {
    "calculadora-mcp": {
      "command": "node",
      "args": [
        "C:\\path\\to\\03-calculadora-mcp\\main.js"
      ],
      "cwd": "C:\\path\\to\\03-calculadora-mcp"
    },
    "monedas-mcp": {
      "command": "node",
      "args": [
        "C:\\path\\to\\04-monedas-mcp\\main.js"
      ],
      "cwd": "C:\\path\\to\\04-monedas-mcp"
    },
    "tiempo-mcp": {
      "command": "node",
      "args": [
        "C:\\path\\to\\05-tiempo-mcp\\main.js"
      ],
      "cwd": "C:\\path\\to\\05-tiempo-mcp"
    },
    "proyectos-mcp": {
      "command": "node",
      "args": [
        "C:\\path\\to\\07-proyectos-mcp\\main.js"
      ],
      "cwd": "C:\\path\\to\\07-proyectos-mcp"
    }
  }
}
```

---

### VS Code & GitHub Copilot Integration

1. Press `Ctrl + Shift + P` (`Cmd + Shift + P` on macOS) and run: `MCP: Open User Configuration`.
2. Configure `mcp.json`:

```json
{
  "mcpServers": {
    "proyectos-mcp": {
      "command": "node",
      "args": [
        "C:\\path\\to\\07-proyectos-mcp\\main.js"
      ],
      "cwd": "C:\\path\\to\\07-proyectos-mcp"
    }
  }
}
```
3. Open the **VS Code Chat** panel, switch to **Agent Mode**, and click the hammer icon to verify active tools.

---

### Docker MCP Gateway (SSE Transport)

To run MCP servers remotely over Server-Sent Events (SSE):

```bash
docker mcp gateway run --transport sse
```
Exposes tools on `http://localhost:8811`, allowing orchestration frameworks like **n8n** or **Obsidian AI agents** to invoke local tools across your network.

---

## 🔒 Git & Security (.gitignore)

To prevent pushing `node_modules`, temporary image uploads, or environment variables to GitHub, ensure a `.gitignore` file exists in the repository root:

```text
# Node dependencies
node_modules/

# Environment files
.env
.env.local

# Express uploaded files
aprender-node/uploads/images/*
!aprender-node/uploads/images/default.png

# Build & Logs
dist/
*.log
```

---

## 🛠️ Troubleshooting

| Issue / Error | Cause | Solution |
| :--- | :--- | :--- |
| **Tools missing in chat** | Invalid path or missing executable in system `PATH`. | Verify absolute path and test via `MCP Inspector`. Escape Windows backslashes (`\\`). |
| **`SyntaxError: Cannot use import statement outside a module`** | Missing ESM flag in `package.json`. | Add `"type": "module"` to `package.json`. |
| **Server disconnects immediately** | `console.log()` interfering with STDIO JSON-RPC stream. | Remove arbitrary `console.log()` statements and use SDK logging. |
| **API Connection Failed** | Express backend or MongoDB local service is offline. | Ensure MongoDB and `aprender-node` (port 3977) are running. |


---

## 📜 Disclaimer & Acknowledgments

- **Educational Purpose:** This repository is an educational guide and reference implementation created for learning how to build and integrate Model Context Protocol (MCP) servers. All code samples and integration guides are provided "as-is" for demonstration and testing purposes.
- **Third-Party Tools & SDKs:** `@modelcontextprotocol/inspector` and `@modelcontextprotocol/sdk` are official tools maintained by the **Model Context Protocol (Anthropic)** team under the **MIT License**. Other external APIs and packages (Open-Meteo, Express, Mongoose, etc.) belong to their respective authors and are used here under open-source terms.
