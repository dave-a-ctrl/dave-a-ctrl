# Valentin Gaulin

**Technical Artist · Automotive visualization · Unreal Engine & Python**

I build tools for artists preparing vehicles, placing them on roads and checking generative edits. I use small, repeatable tests to make visual problems easier to diagnose.

[ArtStation portfolio](https://valentin_gaulin.artstation.com/) · [LinkedIn](https://www.linkedin.com/in/valentingaulin/) · [Watch four studies in 24 seconds](media/reel.mp4)

![AI-generated illustration of a fictional copper coupe in a dark studio](media/coupe.png)

*Fictional coupe generated with ImageGen for the lighting study.*

## Automotive work

[Alpine A110 · Jaune tournesol](https://valentin_gaulin.artstation.com/projects/Z05wD8) · [Bentley Batur · Sand Stone Grey](https://valentin_gaulin.artstation.com/projects/yAkEEO) · [Maserati Quattroporte · Cinematic](https://valentin_gaulin.artstation.com/projects/1NVvwq)

## How much did the edit move?

[![A nine-pixel test shift recovered at 8.97 pixels](media/study-1.png)](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector)

I moved a synthetic door panel **9 pixels** and changed its color. [CGI Fidelity Inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) measured **8.97 pixels**. The overlay below helps me tell a displaced seam from a change in reflections.

![Panel before and after the edit, amplified pixel differences and overlaid edges](media/comparison.png)

[Run the calibration](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#reproduce-the-experiment) · [Inspect the lighting study](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector#lighting-study--copper-coupe)

## Vehicle preparation and placement

| [Blender Vehicle Auditor](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [Unreal wheel clearance](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
|---|---|
| [![Joined and split meshes compared at the centerline](media/study-2.png)](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) | [![Four tire clearances after lifting the chassis](media/study-3.png)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) |
| Two panels look identical. A mesh audit finds two open seam edges on one of them. | A road test revealed penetration at 263 of 288 wheel contacts. The Python demo isolates the height calculation using synthetic inputs. |

## Generative editing and review

- [ComfyUI · CGI to Photo](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) — Follow a 15-node Qwen image edit graph from input to export. The offline check verifies the connections.
- [Creative agents · Review and recovery](https://github.com/dave-a-ctrl/Creative-Agents) — See how the coordinator retries a layout and waits for my approval. This local simulation uses deterministic agents.

## How I work

I define the visual problem, choose what to measure and review the result. I use Codex and Claude to help with implementation, debugging and documentation. These studies use synthetic examples to keep production assets private.

## Usage rights

[Portfolio terms](LICENSE.md) · Code licenses are documented in each project.
