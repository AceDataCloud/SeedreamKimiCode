# Seedream for Kimi Code

<img src="https://cdn.acedata.cloud/9egrbn.png" width="64" height="64" alt="Seedream" />

Generate or edit Seedream images, decompose layers, and retrieve the original task. [简体中文](readme/README_zh_Hans.md)

## Install in Kimi Code

Use Kimi Code CLI 2.8.1 and install [uv](https://docs.astral.sh/uv/getting-started/installation/) so `uvx` is on PATH. Open a reviewed checkout in Kimi and run:

```text
/plugins install /absolute/path/to/SeedreamKimiCode
```

Review and accept Kimi's plugin trust prompt, then run `/reload`. For a source preview from Kimi, use `/plugins install https://github.com/AceDataCloud/SeedreamKimiCode/tree/feat/native-seedream-plugin-20261130`. The [candidate marketplace](docs/marketplace-candidate.json) uses the same source branch.

The extension starts the pinned local package `mcp-seedream-pro==2026.11.27.0`. Set `ACEDATACLOUD_API_TOKEN` in the environment that starts Kimi, using your raw [application API key](https://platform.acedata.cloud/console/applications). For a restricted key, allow `/seedream/images` and `/seedream/tasks` for these operations. Keep your key out of prompts and shared files.

## Find and use the tools

Run `/plugins info seedream-by-ace` to inspect the installed plugin and use `/mcp` to check its server. The manifest enables `seedream_list_models`, `seedream_list_sizes`, `seedream_generate_image`, `seedream_edit_image`, `seedream_decompose_image`, `seedream_get_task`.

Run `/seedream-by-ace:check` for the reference tools. Run `/seedream-by-ace:status TASK_ID` to retrieve an existing task. Generation and edits can use service credits. Select a model and supported size, then use the original task ID for the result.

[Official Kimi custom plugin guide](https://moonshotai.github.io/kimi-code/en/customization/plugins) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.AceDataCloud%2Fmcp-seedream-pro/versions/latest)
