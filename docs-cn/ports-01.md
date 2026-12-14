# MediaMixer · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Prompt Journal](#node-1) | `PromptJournal` | 2 / 0 | `STRING` |
| [Final Frame Selector](#node-2) | `FinalFrameSelector` | 1 / 0 | `IMAGE` |
| [First Frame Selector](#node-3) | `FirstFrameSelector` | 1 / 0 | `IMAGE` |
| [Reverse Frame Sequence](#node-4) | `ReverseFrameSequence` | 1 / 0 | `IMAGE` |
| [Video Merge](#node-5) | `VideoMerge` | 2 / 0 | `IMAGE` |
| [YouTube Video Downloader](#node-6) | `YouTubeVideoDownloader` | 5 / 0 | `STRING` |

<a name="node-1"></a>

### Prompt Journal

工作流标识 `PromptJournal`　·　菜单 `Text`

![Prompt Journal · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_number` | `INT` | 1 ～ 4096 |
| 必填 | `prompts` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-2"></a>

### Final Frame Selector

工作流标识 `FinalFrameSelector`　·　菜单 `🎬🔀MediaMixer`

![Final Frame Selector · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### First Frame Selector

工作流标识 `FirstFrameSelector`　·　菜单 `🎬🔀MediaMixer`

![First Frame Selector · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Reverse Frame Sequence

工作流标识 `ReverseFrameSequence`　·　菜单 `🎬🔀MediaMixer`

![Reverse Frame Sequence · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Images` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### Video Merge

工作流标识 `VideoMerge`　·　菜单 `🎬🔀MediaMixer`

![Video Merge · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Video_A` | `IMAGE` | 图像批次 |
| 必填 | `Video_B` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### YouTube Video Downloader

工作流标识 `YouTubeVideoDownloader`　·　菜单 `🎬🔀MediaMixer`

![YouTube Video Downloader · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio_only` | `BOOLEAN` | 布尔值 |
| 必填 | `download_path` | `STRING` | 文本 |
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 必填 | `save_as_mp4` | `BOOLEAN` | 布尔值 |
| 必填 | `youtube_url` | `STRING` | 文本 |
| 输出 1 | `video_path` | `STRING` | 文本 |
| 输出 2 | `audio_path` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
