# Valentin Gaulin

**Technical Artist · Automotive visualization · Unreal Engine & Python**

I build tools for artists preparing vehicles, placing them on roads and checking generative edits. I use small, repeatable tests to make visual problems easier to diagnose.

[ArtStation portfolio](https://valentin_gaulin.artstation.com/) · [LinkedIn](https://www.linkedin.com/in/valentingaulin/)

[![Alpine A110 in sunflower yellow, rear three-quarter view](media/alpine-a110.webp)](https://valentin_gaulin.artstation.com/projects/Z05wD8)

*[Alpine A110 · Jaune tournesol](https://valentin_gaulin.artstation.com/projects/Z05wD8) · Rendered in Autodesk VRED and edited in Photoshop by Valentin Gaulin.*

## Automotive work

[Bentley Batur · Sand Stone Grey](https://valentin_gaulin.artstation.com/projects/yAkEEO) · [Maserati Quattroporte · Cinematic](https://valentin_gaulin.artstation.com/projects/1NVvwq)

## How much did the edit move?

[![A nine-pixel test shift recovered at 8.97 pixels](media/study-1.png)](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector)

I moved a synthetic door panel **9 pixels** and changed its color. [CGI Fidelity Inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) measured **8.97 pixels**. The overlay below helps me tell a displaced seam from a change in reflections.

![Panel before and after the edit, amplified pixel differences and overlaid edges](media/comparison.png)

[See what changed on the Corvette](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#corvette-c7--difference-map) · [Run six translation tests](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#translation-benchmark) · [Inspect the lighting study](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#lighting-study--copper-coupe)

## Vehicle preparation and placement

| [Blender Vehicle Auditor](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [Unreal wheel clearance](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
|---|---|
| [![Joined and split meshes compared at the centerline](media/study-2.png)](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [![Corvette C7 on a banked road after wheel placement in Unreal Engine](https://raw.githubusercontent.com/dave-a-ctrl/Unreal-Automotive-Pipeline/main/media/corvette-after.jpg)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts) |
| Inspect a seam, select flagged vertices in Blender and export a JSON report. Tested on a 2.19-million-face Corvette mesh. | The Corvette’s right rear tire floated **16.6 mm** above the road. [Compare the two renders and all four wheel measurements](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts). |

## Generative editing and review

- [ComfyUI · CGI to Photo (WIP)](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) — Follow a 15-node Qwen image edit graph from input to export. The offline check verifies the connections.
- [Creative agents · Review and recovery](https://github.com/dave-a-ctrl/Creative-Agents) — Explore [the four-agent publishing workflow](https://github.com/dave-a-ctrl/Creative-Agents#four-agents-and-one-shared-queue). Read [how independent reviewers caught a scale issue](https://github.com/dave-a-ctrl/Creative-Agents/blob/main/render-review.md), then try the local simulation of layout retries and human approval.

## How I work

I define the visual problem, choose what to measure and review the result. I use Codex and Claude to help with implementation, debugging and documentation. These studies use synthetic examples to keep production assets private.

## Usage rights

[Portfolio terms](LICENSE.md) · Code licenses are documented in each project.
