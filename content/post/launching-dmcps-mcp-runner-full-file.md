---
title: "Launching DMCPS MCP Runner — Full File System & S3 Tool Runner on Apify Store"
date: "2026-12-14T18:53:00-08:00"
draft: false
---

# 🚀 DMCPS MCP Runner is now live on the Apify Store!

We're excited to announce the launch of **DMCPS MCP Runner**, our new Apify Actor that wraps **DMCPS** (Docker Model Context Protocol Secured) — a C++20 MCP server — into a production-ready, pay-per-event actor for AI agents and phone apps.

## What it does

DMCPS MCP Runner gives AI agents and mobile applications bounded, container-isolated access to 25+ classic local PC tools — no raw shell, terminal, or Python required on the client side. Perfect for phone apps and AI agents (Unsloth Studio, Cline, Cursor, etc.) that need file system and S3 operations without direct system access.

## 25+ Supported Tools

### Local File System (17 tools)

| Tool | Description |
|---|---|
| `read_file` | Read UTF-8 text from a file |
| `write_file` | Write UTF-8 text to a file |
| `append_file` | Append content to a file |
| `delete_file` | Delete a file |
| `file_exists` | Check if a file/directory exists |
| `list_directory` | List directory contents |
| `create_directory` | Create a directory |
| `delete_directory` | Delete a directory recursively |
| `move_file` | Move/rename a file |
| `copy_file` | Copy a file |
| `search_files` | Search files by pattern |
| `get_file_metadata` | Get file size, timestamps, permissions |
| `read_csv` | Read CSV with headers |
| `read_json` | Read and parse JSON |
| `write_json` | Write JSON with formatting |
| `zip_directory` | Zip a directory |
| `unzip_file` | Unzip a file |

### Shell (1 tool)

| Tool | Description |
|---|---|
| `run_shell_command` | Bounded shell command (30s timeout / 64 KiB output cap) |

### S3 Cluster via rclone (9 tools)

| Tool | Description |
|---|---|
| `s3_write` | Write a file to S3 |
| `s3_read` | Read a file from S3 |
| `s3_list` | List S3 bucket contents |
| `s3_edit` | Edit/append a file on S3 |
| `s3_delete` | Delete an S3 object |
| `s3_move` | Move an S3 object |
| `s3_copy` | Copy an S3 object |
| `s3_file_exists` | Check if an S3 object exists |
| `s3_get_metadata` | Get S3 object metadata |

## Security-First Design

- **Container isolation**: Runs as UID 10001 in a read-only root filesystem with all capabilities dropped and `no-new-privileges`
- **Ephemeral workspace**: Each run gets a clean `/workspace/run` directory — no state persists across runs
- **Path traversal protection**: All file paths are resolved within the approved workspace
- **Write disabled by default**: Must be explicitly enabled via `allowWrite`
- **Bounded execution**: 30s timeout and 64 KiB output cap per tool call
- **Secret handling**: S3 credentials and MCP API key passed as Apify secret inputs

## Built on Debian Trixie (apt-based)

The actor runs on a full Debian trixie container (not slim), with all packages installed via `apt-get` — agent-friendly and transparent. rclone is bundled for S3 cluster support.

## Monetization: Pay-Per-Event

One billable event per tool call executed. Pricing is set to "Pay for usage" on the Apify Store — you only pay for what you use.

## Get Started

- **Actor**: [rmaapk/dmcps-mcp-runner](https://apify.com/rmaapk/dmcps-mcp-runner)
- **Console**: [console.apify.com/actors/lXMeuaCMBwmqT3A31](https://console.apify.com/actors/lXMeuaCMBwmqT3A31)

### Example Input

```json
{
  "tools": [
    {
      "tool": "list_directory",
      "arguments": { "dirPath": "/workspace/run" }
    }
  ],
  "workspacePath": "/workspace/run",
  "allowWrite": false,
  "billPerEvent": true
}
```

## About RMAA Holdings

RMAA Holdings builds AI agent infrastructure and developer tools. DMCPS is MIT-licensed; this actor wrapper monetizes managed/hosted execution on Apify.

Built with ❤️ by **Muhammad Ali, CEO of RMAA Holdings**
