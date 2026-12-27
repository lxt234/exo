# 协同部署说明 · exo 侧

本分支属于本地 AI 协同部署栈的一部分：

| 组件 | 角色 | 仓库 |
|---|---|---|
| NectarLink | 控制面：设备发现、E2EE QUIC、权重文件分发、手机下发命令 | `lxt234/nectarlink` |
| **exo（本仓库）** | Apple Silicon Mac 推理簇：MLX + TB5 RDMA，簇内分层 | `lxt234/exo` |
| pexo | Linux + Android 推理簇：原生 llama.cpp RPC 分层 | `lxt234/pexo` 分支 `collab-rpc` |
| local-ai-mesh | 统一 OpenAI 兼容网关：模型聚合、路由、故障转移 | `lxt234/local-ai-mesh` |

## 本侧职责
- 在多台 Apple Silicon Mac 上组成 exo 集群，承担大模型与高吞吐推理请求。
- 通过 `http://<host>:52415` 提供 OpenAI / Claude / Responses / Ollama 兼容 API，直接作为 `local-ai-mesh` 的一个 backend。
- 集群要求同 namespace、wire version 与 build；TB5 RDMA 需 macOS 26.2+ 且 `rdma_ctl enable`。

## 与协同栈对接
1. 用 NectarLink 的同步文件夹把模型权重同步到各 Mac，或在 exo 侧配置 `EXO_MODELS_READ_ONLY_DIRS` 指向共享目录。
2. 启动 exo（`brew install --cask exo` 或 `uv run exo`），在 `config.json` 中把本节点地址加入 `backends`：
   ```json
   {"name": "exo-mac-cluster", "base_url": "http://<mac-ip>:52415", "models": ["*"], "priority": 5}
   ```
3. 启动 `local-ai-mesh`，客户端统一指向网关 `/v1`。

## 边界
同一模型只能在 exo 簇内分层；exo 与 pexo 的 MLX / llama.cpp RPC 协议不互通，跨簇由网关路由而非张量并行。训练请另用 MLX LoRA。
