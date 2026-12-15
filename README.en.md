# MediaMixer

[简体中文](README.md) · English

## About

Extract the first or last frame of a clip, reverse a frame sequence, or join clips to review a transition.

**Features**

- Extract the first or last frame of a clip
- Reverse a complete frame sequence
- Join two frame sequences into a single image batch

<a name="catalog"></a>

[Browse all 6 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Start a shot from the previous final frame</summary>

1. Load the preceding clip's frames.
2. Extract the last frame.
3. Use it to start the next clip.
4. Join clips and inspect the transition.

Nodes · [Final Frame Selector](docs-en/ports-01.md#node-2) · [Video Merge](docs-en/ports-01.md#node-5)

![Start a shot from the previous final frame (Chinese diagram)](docs-cn/art/workflow.svg)

![Final Frame Selector wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Reverse a two-frame sequence</summary>

Batch an image with its inverted copy, then reverse the frame order.

Example node · [Reverse Frame Sequence](docs-en/ports-01.md#node-4)

![Reverse a two-frame sequence](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Reverse a two-frame sequence · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/062-reverse-frames.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-mediamixer-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Final Frame Selector`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
