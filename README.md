# Valentin Gaulin

**Technical Artist · Automotive CGI · Procedural tools**

![Fictional copper coupe under strip lighting in a dark studio](media/coupe.png)

I build tools for automotive visualization, from inspecting a mesh in Blender to checking whether a generative edit has moved a door handle. My work combines art direction, Unreal Engine and Python.

[Watch the four technical studies · 24 seconds](media/reel.mp4)

## Selected work

| Render fidelity | Mesh inspection |
|---|---|
| [![A nine-pixel shift measured at 8.97 px, with a paint color change](media/study-1.png)](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) | [![Two joined faces compared with two faces split at the centerline](media/study-2.png)](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor) |
| Measure what changed in a generative edit. | Locate open edges on a vehicle centerline. |

| Vehicle placement | Generative editing |
|---|---|
| [![A two-centimeter chassis lift clears the road at all four tires](media/study-3.png)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) | [![Four selected steps in the 15-node Qwen edit graph](media/study-4.png)](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) |
| Check tire clearance on an uneven road. | Compare actual Qwen edits on an RTX 5090. |

## [Creative agents | Review and recovery](https://github.com/dave-a-ctrl/Creative-Agents)

I used Codex and Claude to build a multi-agent workflow for design and publishing. The coordinator retries failed steps. I review designs before publication. The repository includes a local simulation of the handoff.

## A controlled test

![Reference panel, changed paint and handle, amplified differences and edge alignment](comparison.png)

A nine-pixel shift in a synthetic door panel came back as **8.97 pixels** in the [fidelity inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector). The lower panels show amplified differences and overlapping edges.

The fictional coupe is an AI-generated illustration. I used AI assistance for scripting and documentation. The studies use synthetic examples independent of client assets.
