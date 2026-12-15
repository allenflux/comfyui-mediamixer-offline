# MediaMixer · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### Text

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Prompt Journal](ports-01.md#node-1) | `PromptJournal` | 2 / 0 | `STRING` |

<a name="group-2"></a>

### 🎬🔀MediaMixer

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Final Frame Selector](ports-01.md#node-2) | `FinalFrameSelector` | 1 / 0 | `IMAGE` |
| [First Frame Selector](ports-01.md#node-3) | `FirstFrameSelector` | 1 / 0 | `IMAGE` |
| [Reverse Frame Sequence](ports-01.md#node-4) | `ReverseFrameSequence` | 1 / 0 | `IMAGE` |
| [Video Merge](ports-01.md#node-5) | `VideoMerge` | 2 / 0 | `IMAGE` |
| [YouTube Video Downloader](ports-01.md#node-6) | `YouTubeVideoDownloader` | 5 / 0 | `STRING` |
