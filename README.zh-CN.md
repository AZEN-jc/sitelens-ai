# SiteLens AI

[English](README.md) · [简体中文](README.zh-CN.md)

[![CI](https://github.com/AZEN-jc/sitelens-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/AZEN-jc/sitelens-ai/actions/workflows/ci.yml)
[![License: GPL v3+](https://img.shields.io/badge/License-GPLv3%2B-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](pyproject.toml)
[![Vue 3](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20TypeScript-42b883.svg)](frontend/package.json)

基于公开证据的网站技术特征识别与分析工具。每项识别都附带命中的 HTTP 响应证据；可选 AI 仅用于解释结构化证据，不参与技术存在性的判定。

系统完全在本机回环地址（`127.0.0.1`）运行，不依赖云端、无需账号，也不落盘保存完整网页 HTML。

---

## 核心能力

- **证据可追溯的技术识别**：通过普通 HTTP `GET` 采集公开响应信号，基于 `backend/fingerprints/technologies.json` 中的 61 条自研指纹规则匹配技术，记录证据来源、命中片段、证据类型（直接/间接）与规则权重。
- **本机历史与并排对比**：使用本机 SQLite（`data/sitelens.sqlite`）保存检测摘要、技术结果与证据，支持对任意两次检测执行对比（新观察到 / 本次未观察到 / 证据变化 / 证据相同）。
- **独立可打印报告**：支持导出自包含 HTML 报告（支持浏览器直接打印为 PDF）与结构化 JSON 报告。
- **可选 AI 解读**：可在“设置”页接入任意 OpenAI 兼容的 Chat Completions 接口，在用户确认待发送的最小结构化摘要后生成解读文本。
- **零依赖离线演示**：内置仅依赖 Python 标准库的离线演示服务（`scripts/serve-offline.py`），断网或无构建环境也可直接体验完整界面与报告导出。

## 快速开始

### 环境要求

- Python `>=3.11`（建议使用 [`uv`](https://docs.astral.sh/uv/)）
- Node.js `>=22.22.2 <23 || >=24.15.0` 与 `pnpm` `11.x`

### 安装与启动

```sh
uv sync --all-extras
cd frontend && pnpm install --frozen-lockfile && cd ..
./scripts/start.sh
```

`./scripts/start.sh` 会自动检查依赖、按需构建前端产物、写入初始示例记录并启动绑定在 `127.0.0.1:8000` 的服务，同时打开浏览器。

### 零依赖离线演示

如果只想在断网或无 Node.js / uv 环境下快速预览界面、证据追踪、历史对比与报告导出，可直接运行：

```sh
python3 scripts/serve-offline.py
```

随后访问 `http://127.0.0.1:8010`（仅需 Python 3 标准库）。

## 检查与测试

运行完整的后端与前端自动化验证（`pytest`、`ruff`、`vitest`、`vue-tsc` 类型检查与 `vite build`）：

```sh
./scripts/verify-all.sh
```

## 安全与能力边界

- **仅限公开 HTTP(S) GET 请求**：不进行漏洞探测、登录绕过或无头浏览器动态渲染；输入裸域名时默认补全 `https://`。
- **SSRF 防护**：拒绝 URL 中的凭据字段，拒绝本机、私网和保留 IP 段；连接时固定已校验的公网 IP 并保留原始 `Host` / TLS SNI，且每一跳重定向（最多 5 跳）都会重新校验。扫描请求显式忽略系统代理（`trust_env=False`），单次超时 30 秒，响应体上限 5 MiB。
- **密钥仅存内存**：AI API Key 只保留在后端进程内存中，不落盘、不通过状态接口回传；若模型在输出中回显密钥，保存前会自动脱敏替换为 `[redacted]`。
- **数据最小化**：入库前剥离 URL 的查询参数与片段（Query / Fragment），匹配完成后即丢弃原始 HTML。
- **单机工具定位**：服务无账号认证，仅绑定 `127.0.0.1`，请勿直接暴露至共享网络或公网。详见 [SECURITY.md](SECURITY.md)。

## 相关文档

- [系统架构](docs/ARCHITECTURE.md)
- [API 参考](docs/API.md)
- [系统架构与流程图](docs/DIAGRAMS.md)
- [技术选型与许可证依据](docs/TECH_SELECTION.md)
- [第三方来源与许可证声明](THIRD_PARTY_NOTICES.md)
- [贡献指南](CONTRIBUTING.md)

## 开源许可

本项目采用 **GPL-3.0-or-later** 许可证发布，详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
