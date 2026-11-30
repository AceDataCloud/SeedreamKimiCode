# 在 Kimi Code 中使用 Seedream

用 Seedream 生成及编辑图片、拆分图层，并查询原任务。

使用 Kimi Code CLI 2.8.1 并安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)。本地审阅源码后，在 Kimi 中运行：

```text
/plugins install /absolute/path/to/SeedreamKimiCode
```

确认信任提示，然后运行 `/reload`。也可在 Kimi 中使用 `/plugins install https://github.com/AceDataCloud/SeedreamKimiCode/tree/feat/native-seedream-plugin-20261130` 预览候选分支。[候选目录](../docs/marketplace-candidate.json)使用相同来源。

在启动 Kimi 的环境中设置 `ACEDATACLOUD_API_TOKEN`，填入 [应用 API Key](https://platform.acedata.cloud/console/applications) 的原始值。如果限制了 API，请为这些操作允许 `/seedream/images` 和 `/seedream/tasks`。

运行 `/plugins info seedream-by-ace` 查看插件，使用 `/mcp` 检查服务器。`/seedream-by-ace:check` 可读取参考信息。使用 `/seedream-by-ace:status TASK_ID` 查询现有任务。生成或编辑会使用服务额度。

[英文指南](../README.md) · [Kimi 插件文档](https://moonshotai.github.io/kimi-code/en/customization/plugins)
