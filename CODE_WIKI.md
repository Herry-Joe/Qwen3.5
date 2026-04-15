# Qwen3.5 项目 Code Wiki

## 目录
1. [项目概述](#项目概述)
2. [项目架构](#项目架构)
3. [主要模块](#主要模块)
4. [模型规格](#模型规格)
5. [运行与部署](#运行与部署)
6. [依赖关系](#依赖关系)
7. [许可证与引用](#许可证与引用)
8. [社区与支持](#社区与支持)

---

## 项目概述

### 项目简介
Qwen3.5 是由阿里云 Qwen 团队开发的新一代大型多模态语言模型，代表了在多模态学习、架构效率、强化学习规模和全球可访问性方面的重大突破。

### 核心特性
- **统一视觉-语言基础**：数万亿多模态令牌的早期融合训练
- **高效混合架构**：门控增量网络 (Gated Delta Networks) 与稀疏混合专家 (MoE) 相结合
- **可扩展的强化学习泛化**：在百万级智能体环境中进行强化学习
- **全球语言覆盖**：支持 201 种语言和方言
- **下一代训练基础设施**：接近 100% 的多模态训练效率

### 项目信息
- **官方网站**: [Qwen Chat](https://chat.qwen.ai/)
- **Hugging Face**: [Qwen](https://huggingface.co/Qwen)
- **ModelScope**: [Qwen](https://modelscope.cn/organization/qwen)
- **发布博客**: [Qwen3.5 Blog](https://qwen.ai/blog?id=qwen3.5)

---

## 项目架构

### 目录结构
```
/workspace/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml          # Bug 报告模板
│   │   └── config.yml              # Issue 配置
│   └── workflows/
│       └── inactive.yml            # 处理未活跃线程的工作流
├── LICENSE                          # Apache 2.0 许可证
├── README.md                        # 项目主文档
└── CODE_WIKI.md                     # 本文档
```

### 架构设计要点

#### 1. 多模态融合架构
- **早期融合训练**：在模型早期阶段融合视觉和语言信息
- **统一表示空间**：文本和图像共享同一表示空间

#### 2. 高效混合架构
- **门控增量网络 (Gated Delta Networks)**
- **稀疏混合专家 (Sparse Mixture-of-Experts)**
- 高吞吐量推理，低延迟和成本开销

#### 3. 强化学习框架
- 百万级智能体环境
- 渐进式复杂任务分布
- 异步 RL 框架支持大规模智能体脚手架

---

## 主要模块

### 1. 模型权重模块
模型权重通过以下平台发布：

#### Hugging Face Hub
- **访问地址**: [Qwen Collections](https://huggingface.co/collections/Qwen/qwen35)
- **模型 ID 格式**: `Qwen/Qwen3.5-<size>[-<variant>]`
- **下载方式**: 
  - 自动下载：通过模型框架指定模型 ID
  - 手动下载：`huggingface download` 或 `git clone`

#### ModelScope
- **访问地址**: [Qwen Collections](https://modelscope.cn/collections/Qwen/Qwen35)
- **环境变量配置**:
  - `SGLANG_USE_MODELSCOPE=true`
  - `VLLM_USE_MODELSCOPE=true`

### 2. 官方应用模块

#### Qwen Chat
- **功能**: Web UI 界面，桌面和移动应用
- **特色**: 深度研究、网页开发、自适应工具使用
- **访问地址**: [chat.qwen.ai](https://chat.qwen.ai)

#### Qwen API
- **提供方**: 阿里云模型工作室 (Alibaba Cloud Model Studio)
- **兼容性**: OpenAI 和 Anthropic API 规范
- **访问地址**: [modelstudio.alibabacloud.com](https://modelstudio.alibabacloud.com/)

#### Qwen Code
- **类型**: 开源终端 AI 智能体
- **优化**: 专门为 Qwen 模型优化
- **功能**: 理解大型代码库、自动化繁琐工作
- **仓库**: [Qwen Code](https://github.com/QwenLM/qwen-code)
- **文档**: [qwen-code-docs](https://qwenlm.github.io/qwen-code-docs/)

#### Qwen Agent
- **类型**: 开源 AI 智能体框架
- **功能**: 基于 Qwen 的指令跟随、工具使用、规划和记忆能力
- **仓库**: [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent)
- **文档**: [Qwen-Agent Docs](https://qwenlm.github.io/Qwen-Agent/en/)

### 3. GitHub 社区模块

#### Issue 管理
- **Bug 报告**: 使用 [bug_report.yml](file:///workspace/.github/ISSUE_TEMPLATE/bug_report.yml)
- **功能请求**: 通过 Discussions 的 Polls 类别
- **问答**: 通过 Discussions 的 Q&A 类别

#### 自动化工作流
- **未活跃线程处理**: [inactive.yml](file:///workspace/.github/workflows/inactive.yml)
  - Issue 30 天未活跃标记为 stale
  - 再过 7 天自动关闭
  - 关闭后 30 天自动锁定

---

## 模型规格

### 模型家族

#### 大规模模型
| 模型名称 | 参数规模 | 类型 | 发布日期 |
|---------|---------|------|---------|
| Qwen3.5-397B-A17B | 397B (活跃 17B) | MoE | 2026-02-16 |
| Qwen3.5-122B-A10B | 122B (活跃 10B) | MoE | 2026-02-24 |
| Qwen3.5-35B-A3B | 35B (活跃 3B) | MoE | 2026-02-24 |
| Qwen3.5-27B | 27B | Dense | 2026-02-24 |

#### 中小规模模型
| 模型名称 | 参数规模 | 类型 | 发布日期 |
|---------|---------|------|---------|
| Qwen3.5-9B | 9B | Dense | 2026-03-02 |
| Qwen3.5-4B | 4B | Dense | 2026-03-02 |
| Qwen3.5-2B | 2B | Dense | 2026-03-02 |
| Qwen3.5-0.8B | 0.8B | Dense | 2026-03-02 |

### 基准测试结果
- 详细结果请参考 [发布博客](https://qwen.ai/blog?id=qwen3.5)
- 基准测试图表位于 README 文档中

---

## 运行与部署

### 本地使用

#### 1. Hugging Face Transformers
```bash
# 启动服务器
transformers serve --port 8000 --continuous-batching

# 命令行交互
transformers chat Qwen/Qwen3.5-35B-A3B
```

- **API 端点**: `http://localhost:8000/v1` (OpenAI 兼容)
- **自动下载**: 从 Hugging Face Hub 自动下载模型

#### 2. llama.cpp
- 支持文本和视觉模型
- 查找 Hugging Face Hub 上以 GGUF 结尾的模型
- 项目地址: [llama.cpp](https://github.com/ggml-org/llama.cpp)

#### 3. MLX (Apple Silicon)
- **文本模型**: [mlx-lm](https://github.com/ml-explore/mlx-lm)
- **视觉+文本模型**: [mlx-vlm](https://github.com/Blaizzy/mlx-vlm)
- 查找 Hugging Face Hub 上以 MLX 结尾的模型

### 部署方案

#### 1. SGLang
```bash
python -m sglang.launch_server \
  --model-path Qwen/Qwen3.5-35B-A3B \
  --port 8000 \
  --tp-size 4 \
  --context-length 262144 \
  --reasoning-parser qwen3
```
- **API 端点**: `http://localhost:30000/v1`
- **项目地址**: [SGLang](https://github.com/sgl-project/sglang)

#### 2. vLLM
```bash
vllm serve Qwen/Qwen3.5-35B-A3B \
  --port 8000 \
  --tensor-parallel-size 4 \
  --max-model-len 262144 \
  --reasoning-parser qwen3
```
- **API 端点**: `http://localhost:8000/v1`
- **项目地址**: [vLLM](https://github.com/vllm-project/vllm)

### 微调

推荐使用以下训练框架进行微调：
- [UnSloth](https://github.com/unslothai/unsloth)
- [Swift](https://github.com/modelscope/swift)
- [Llama-Factory](https://github.com/hiyouga/LLaMA-Factory)

支持的微调方法：
- SFT (Supervised Fine-Tuning)
- DPO (Direct Preference Optimization)
- GRPO (Group Relative Preference Optimization)

---

## 依赖关系

### 模型框架依赖

#### 推理框架
| 框架 | 用途 | 关键特性 |
|-----|------|---------|
| transformers | 模型定义、推理、训练 | 内置服务功能 |
| llama.cpp | 轻量化推理 | 广泛硬件支持 |
| mlx-lm | Apple Silicon 文本推理 | 原生 Apple 优化 |
| mlx-vlm | Apple Silicon 视觉推理 | 多模态支持 |
| SGLang | 快速服务 | OpenAI 兼容 API |
| vLLM | 高吞吐推理 | 内存高效 |

#### 训练框架
| 框架 | 用途 |
|-----|------|
| UnSloth | 高效微调 |
| Swift | ModelScope 微调工具 |
| Llama-Factory | 统一微调框架 |

### 平台依赖
- Hugging Face Hub (主要)
- ModelScope (备选，用于无法访问 Hugging Face 的用户)

---

## 许可证与引用

### 许可证
- **类型**: Apache License 2.0
- **文件**: [LICENSE](file:///workspace/LICENSE)
- **适用范围**: 所有开源权重模型

### 引用
如果使用 Qwen3.5，请引用：

```bibtex
@misc{qwen3.5,
    title  = {{Qwen3.5}: Towards Native Multimodal Agents},
    author = {{Qwen Team}},
    month  = {February},
    year   = {2026},
    url    = {https://qwen.ai/blog?id=qwen3.5}
}
```

---

## 社区与支持

### 官方渠道
- **Discord**: [Qwen Discord](https://discord.gg/CV4E9rpNSD)
- **微信**: [WeChat Groups](https://github.com/QwenLM/Qwen/blob/main/assets/wechat.png)

### GitHub 社区
- **Issues**: 报告 Bug 和问题
- **Discussions**: 
  - Polls: 功能请求和投票
  - Q&A: 问答
  - General: 一般讨论

### 相关项目
- [Qwen Code](https://github.com/QwenLM/qwen-code) - 终端 AI 智能体
- [Qwen Agent](https://github.com/QwenLM/Qwen-Agent) - AI 智能体框架

---

## 更新日志

### 2026-03-02
- 发布 Qwen3.5-9B, Qwen3.5-4B, Qwen3.5-2B, Qwen3.5-0.8B

### 2026-02-24
- 发布 Qwen3.5-122B-A10B, Qwen3.5-35B-A3B, Qwen3.5-27B

### 2026-02-16
- 发布 Qwen3.5，首个模型为 Qwen3.5-397B-A17B MoE

### 2025-09-11
- 发布 Qwen3-Next-80B-A3B (历史版本)

---

*本文档最后更新: 2026-04-15*
