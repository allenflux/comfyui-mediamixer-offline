# MediaMixer · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Prompt Journal](#node-1) | `PromptJournal` | 2 / 0 | `STRING` |
| [Final Frame Selector](#node-2) | `FinalFrameSelector` | 1 / 0 | `IMAGE` |
| [First Frame Selector](#node-3) | `FirstFrameSelector` | 1 / 0 | `IMAGE` |
| [Reverse Frame Sequence](#node-4) | `ReverseFrameSequence` | 1 / 0 | `IMAGE` |
| [Video Merge](#node-5) | `VideoMerge` | 2 / 0 | `IMAGE` |
| [YouTube Video Downloader](#node-6) | `YouTubeVideoDownloader` | 5 / 0 | `STRING` |

<a name="node-1"></a>

### Prompt Journal

Workflow ID `PromptJournal` · Menu `Text`

![Prompt Journal · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_number` | `INT` | 1 to 4096 |
| Required | `prompts` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-2"></a>

### Final Frame Selector

Workflow ID `FinalFrameSelector` · Menu `🎬🔀MediaMixer`

![Final Frame Selector · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### First Frame Selector

Workflow ID `FirstFrameSelector` · Menu `🎬🔀MediaMixer`

![First Frame Selector · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Reverse Frame Sequence

Workflow ID `ReverseFrameSequence` · Menu `🎬🔀MediaMixer`

![Reverse Frame Sequence · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Images` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-5"></a>

### Video Merge

Workflow ID `VideoMerge` · Menu `🎬🔀MediaMixer`

![Video Merge · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Video_A` | `IMAGE` | Image batch |
| Required | `Video_B` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-6"></a>

### YouTube Video Downloader

Workflow ID `YouTubeVideoDownloader` · Menu `🎬🔀MediaMixer`

![YouTube Video Downloader · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio_only` | `BOOLEAN` | Boolean |
| Required | `download_path` | `STRING` | Text |
| Required | `resolution` | `COMBO` | Dropdown |
| Required | `save_as_mp4` | `BOOLEAN` | Boolean |
| Required | `youtube_url` | `STRING` | Text |
| Output 1 | `video_path` | `STRING` | Text |
| Output 2 | `audio_path` | `STRING` | Text |

[Node index](nodes.md)
