# Valentin Gaulin

**Technical Artist · Automotive visualization · Unreal Engine & Python**

I build tools for artists preparing vehicles, placing them on roads and checking generative edits. I use small, repeatable tests to make visual problems easier to diagnose.

[ArtStation portfolio](https://valentin_gaulin.artstation.com/) · [LinkedIn](https://www.linkedin.com/in/valentingaulin/) · [Four animated tool demos · 24 s MP4](media/reel.mp4)

[![Alpine A110 in sunflower yellow, rear three-quarter view](media/alpine-a110.webp)](https://valentin_gaulin.artstation.com/projects/Z05wD8)

*[Alpine A110 · Jaune tournesol](https://valentin_gaulin.artstation.com/projects/Z05wD8) · Rendered in Autodesk VRED and edited in Photoshop by Valentin Gaulin.*

## Automotive work

[Bentley Batur · Sand Stone Grey](https://valentin_gaulin.artstation.com/projects/yAkEEO) · [Maserati Quattroporte · Cinematic](https://valentin_gaulin.artstation.com/projects/1NVvwq)

## How much did the edit move?

[![A nine-pixel test shift recovered at 8.97 pixels](media/study-1.png)](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector)

I moved a synthetic door panel **9 pixels** and changed its color. [CGI Fidelity Inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) measured **8.97 pixels**. The overlay below helps me tell a displaced seam from a change in reflections.

![Panel before and after the edit, amplified pixel differences and overlaid edges](media/comparison.png)

[Run six translation tests](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#translation-benchmark) · [Inspect the lighting study](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#lighting-study--copper-coupe)

## Vehicle preparation and placement

| [Blender Vehicle Auditor](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [Unreal wheel clearance](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
|---|---|
| [![Joined and split meshes compared at the centerline](media/study-2.png)](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [![Four tire clearances after lifting the chassis](media/study-3.png)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
| Open the Vehicle panel in Blender to check a hood for coincident vertices and open edges. | A road test revealed penetration at 263 of 288 wheel contacts. The Unreal Engine 5.8 demo traces all four wheels on a 9° incline. |

## Generative editing and review

- [ComfyUI · CGI to Photo](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) — Follow a 15-node Qwen image edit graph from input to export. The offline check verifies the connections.
- [Creative agents · Review and recovery](https://github.com/dave-a-ctrl/Creative-Agents) — Read [how independent reviewers caught a scale issue](https://github.com/dave-a-ctrl/Creative-Agents/blob/main/render-review.md), then try the local simulation of layout retries and human approval.

## How I work

I define the visual problem, choose what to measure and review the result. I use Codex and Claude to help with implementation, debugging and documentation. These studies use synthetic examples to keep production assets private.

## Usage rights

[Portfolio terms](LICENSE.md) · Code licenses are documented in each project.
