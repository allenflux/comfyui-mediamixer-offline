# MediaMixer

简体中文 · [English](README.en.md)

## 简介

从视频序列提取首尾帧、反转帧序或合并片段。

**主要功能**

- 分别提取一段视频的首帧和末帧
- 支持反转整段帧序列
- 可将两段视频帧合并为一个图像批次

<a name="catalog"></a>

[查看全部 6 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用上一镜头的末帧衔接下一镜</summary>

需要让两个镜头自然衔接时，可以取出前一段的末帧作为下一段的起始参考。合并片段后回放连接处，检查动作和构图是否连续。

相关节点　[Final Frame Selector](docs-cn/ports-01.md#node-2) · [Video Merge](docs-cn/ports-01.md#node-5)

![用上一镜头的末帧衔接下一镜](docs-cn/art/workflow.svg)

![Final Frame Selector 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>颠倒两帧的顺序</summary>

把原图与反色图按顺序组成一批，再反转这两帧的排列顺序。

示例节点　[Reverse Frame Sequence](docs-cn/ports-01.md#node-4)

![颠倒两帧的顺序](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[颠倒两帧的顺序 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/062-reverse-frames.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-mediamixer-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Final Frame Selector`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-mediamixer-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-MediaMixer](https://github.com/DoctorDiffusion/ComfyUI-MediaMixer.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`1` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
