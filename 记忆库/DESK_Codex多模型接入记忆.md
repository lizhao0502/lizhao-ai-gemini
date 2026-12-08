# Codex 多模型接入与迁移记忆

> 用途：在新电脑上恢复 Codex 桌面端的 ChatGPT + DeepSeek 模型选择；也用于排查“UniGate 已显示模型，但 Codex 下拉没有 DeepSeek”。
>
> 最后验证：2026-09-18。本文件不保存 API Key、OAuth Token、Cookie 或密码。

## 目标与当前架构

目标是让 Codex 桌面端的模型下拉同时显示 OpenAI 官方模型与 DeepSeek 模型，并由本机 UniGate 统一转发：

```text
Codex 桌面端
  -> http://127.0.0.1:17888/codex（UniGate）
  -> OpenAI Official（UniGate 独立 OAuth） / DeepSeek（CC Switch 保存 API Key）
```

本机实际可用目录（2026-09-18）：

- OpenAI：`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`、`gpt-5.5`、`gpt-reserve`、`codex-auto-review`。
- DeepSeek：`deepseek-flash`、`deepseek-v4-flash`、`deepseek-v4-pro`。

UniGate 的同名模型路由可以在菜单栏即时切换，客户端无须重启；首次让 Codex 读到新的模型目录时，仍须完全退出并重新打开 ChatGPT/Codex。

## 关键结论与踩坑

1. DeepSeek 官方 Codex 安装脚本是“全局切换”方案，会将 `~/.codex/config.toml` 改为 DeepSeek 提供商，并写入只含 DeepSeek 的 `models.json`。它不会在 Codex 原生下拉中与 ChatGPT 模型并存。
2. CC Switch 与 UniGate 是两层：CC Switch 保存供应商、密钥与 Codex 客户端配置；UniGate 在本机端口 `17888` 做实际模型路由。
3. UniGate 的 OpenAI Official 登录不能复用 Codex CLI/桌面端已有 OAuth；换电脑后必须在 UniGate 中单独完成一次 ChatGPT 登录。DeepSeek Key 同样需要重新填写，且不应写入仓库或聊天。
4. UniGate 本地 `/codex/v1/models` 已列出模型，并不保证 Codex 桌面端下拉自动显示。桌面端使用启动时读取的 `model_catalog_json`；若没有显式合并目录，下拉通常仍只显示本机的 OpenAI 缓存。
5. 将 CC Switch 当前供应商切回 OpenAI Official，可能覆盖 `~/.codex/config.toml`，使 `model_provider` 和 UniGate 地址消失；这会导致 DeepSeek 再次从 Codex 下拉消失。最终应以本文件“最终 Codex 配置”作为准。
6. UniGate v0.1.16 的界面没有单独名为“供应商”的页面。菜单栏窗口顶部有 Claude Code / Claude Desktop / Codex 三个页签，右侧是“设置”；Codex 页显示模型卡片。以实际界面为准，不要按旧版教程硬找入口。
7. 不要同时启动多个 UniGate 实例；第二个实例会报端口 `17888` 已被占用。健康检查成功且仅保留一个实例即可。

## 新电脑完整恢复步骤

1. 安装当前版本的 CC Switch，首次启动以生成 `~/.cc-switch/cc-switch.db`。
2. 从 UniGate 官方 GitHub Release 安装当前版本。项目未使用 Apple Developer ID；仅对官方 Release 的应用执行项目提供的隔离属性移除步骤。启动后应有本地健康接口：`http://127.0.0.1:17888/__manager/health`。
3. 在 CC Switch 的 Codex 供应商中添加 DeepSeek，填写 DeepSeek API Key，并配置需要的模型；密钥只存本机钥匙串/应用配置，绝不入 Git。
4. 在 UniGate 中导入 Codex 本地入口，并对 OpenAI Official 完成 UniGate 自己的 ChatGPT OAuth 登录；随后执行模型探测。确认 UniGate 的 `/__manager/catalog` 同时有 OpenAI 与 DeepSeek 候选模型。
5. 生成合并模型目录：将 `~/.codex/models_cache.json` 中当前 UniGate 实际返回的 OpenAI 模型与 CC Switch/DeepSeek 目录合并；不要机械保留已不在 UniGate `/codex/v1/models` 中的模型。保存为 `~/.codex/unigate-model-catalog.json`。
6. 将 Codex 配置改为下文的最终配置，再完全退出并重开 ChatGPT/Codex。只重开对话不够。

## 最终 Codex 配置

在 `~/.codex/config.toml` 的根级字段中保留当前默认模型与推理级别，并加入：

```toml
model_provider = "unigate"
model_catalog_json = "/Users/<当前用户名>/.codex/unigate-model-catalog.json"

[model_providers.unigate]
name = "UniGate local router"
base_url = "http://127.0.0.1:17888/codex"
wire_api = "responses"
requires_openai_auth = false
```

`model_catalog_json` 的路径必须按新电脑的实际用户名修改。`unigate-model-catalog.json` 必须同时包含 OpenAI 与 DeepSeek 元数据；只引用 DeepSeek 的旧目录会重现“只剩 DeepSeek”，只引用 OpenAI 缓存则会重现“没有 DeepSeek”。

## 验证清单

不发送推理请求也可完成下面验证：

```text
GET http://127.0.0.1:17888/__manager/health
GET http://127.0.0.1:17888/__manager/catalog
GET http://127.0.0.1:17888/codex/v1/models
```

通过标准：

- health 为 `ok: true`；
- catalog 中 OpenAI Official 与 DeepSeek 都有候选模型；
- `/codex/v1/models` 同时列出 GPT 和 `deepseek-*`；
- `config.toml` 中存在 `model_provider = "unigate"`、UniGate 的本地地址及合并后的 `model_catalog_json`；
- 完全重开 ChatGPT/Codex 后，端内下拉同时出现 GPT 和 DeepSeek。

若模型目录正确但某个模型仍不能调用，先检查该模型是否真的在 UniGate `/codex/v1/models` 返回中，再检查 UniGate 账号登录状态或 DeepSeek Key；不要先改动现有配置。

## 2026-09-18 本机文件与恢复点

- 当前配置的备份：`~/.codex/config.toml.before-unigate-20260918-1637.bak`。
- 当前合并目录：`~/.codex/unigate-model-catalog.json`。
- UniGate 默认本地数据：`~/Library/Application Support/UniGate/`；其中不应复制或提交钥匙串凭据。
- 当前用户应用安装位置：`/Users/lizhao/Applications/CC Switch.app`、`/Users/lizhao/Applications/CC Uni Gate.app`。新电脑可按实际路径安装，不必复制应用包。
