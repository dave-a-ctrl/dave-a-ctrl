# Valentin Gaulin

**Technical Artist · Automotive visualization · Unreal Engine & Python**

I build tools for artists preparing vehicles, placing them on roads and checking generative edits. I use small, repeatable tests to make visual problems easier to diagnose.

[ArtStation portfolio](https://valentin_gaulin.artstation.com/) · [LinkedIn](https://www.linkedin.com/in/valentingaulin/)

[![Alpine A110 in sunflower yellow, rear three-quarter view](media/alpine-a110.webp)](https://valentin_gaulin.artstation.com/projects/Z05wD8)

*[Alpine A110 · Jaune tournesol](https://valentin_gaulin.artstation.com/projects/Z05wD8) · Rendered in Autodesk VRED and edited in Photoshop by Valentin Gaulin.*

## Automotive work

[Bentley Batur · Sand Stone Grey](https://valentin_gaulin.artstation.com/projects/yAkEEO) · [Maserati Quattroporte · Cinematic](https://valentin_gaulin.artstation.com/projects/1NVvwq)

## Did the AI edit preserve the car?

[![Front rim before and after an AI lighting edit](https://raw.githubusercontent.com/dave-a-ctrl/CGI-Fidelity-Inspector/main/media/rim-review.png)](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#review-an-ai-edit)

I use [CGI Fidelity Inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) to check the rims, headlamp and grille after a lighting edit. The side-by-side report helps me inspect changes to the spokes and separate them from reflections. This example uses a fictional coupe.

[Run the detail review](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#review-an-ai-edit) · [Check the calibration](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#translation-benchmark)

## Vehicle preparation and placement

| [Blender Vehicle Auditor](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [Unreal wheel clearance](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
|---|---|
| [![Corvette C7 in Blender 5.1 with the Vehicle Auditor panel](https://raw.githubusercontent.com/dave-a-ctrl/Blender-Vehicle-Auditor/main/media/corvette-audit.png)](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [![Corvette C7 on a banked road after wheel placement in Unreal Engine](https://raw.githubusercontent.com/dave-a-ctrl/Unreal-Automotive-Pipeline/main/media/corvette-after.jpg)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts) |
| Inspect a seam, select flagged vertices in Blender and export a JSON report. Tested on a 2.19-million-face Corvette mesh. | The Corvette’s right rear tire floated **16.6 mm** above the road. [Compare the two renders and all four wheel measurements](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts). |

## Generative editing and review

- [ComfyUI · CGI to Photo (WIP)](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) — Follow a 15-node Qwen image edit graph from input to export. The offline check verifies the connections.
- [Creative agents · Review and recovery](https://github.com/dave-a-ctrl/Creative-Agents) — Explore [the four-agent publishing workflow](https://github.com/dave-a-ctrl/Creative-Agents#four-agents-and-one-shared-queue). Read [how independent reviewers caught a scale issue](https://github.com/dave-a-ctrl/Creative-Agents/blob/main/render-review.md), then try the local simulation of layout retries and human approval.

## How I work

I define the visual problem, choose what to measure and review the result. I use Codex and Claude to help with implementation, debugging and documentation. These studies use synthetic examples to keep production assets private.

## Usage rights

[Portfolio terms](LICENSE.md) · Code licenses are documented in each project.
