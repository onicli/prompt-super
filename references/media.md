# Visuals, sound, and 3D

For a new piece, describe what the audience should see or hear. For an edit, start with the source and identify what should change.

**Still images.** For generation, describe the subject and relationships that matter in the frame. “A small red boat almost lost against a wide, grey lake” gives a different composition from “a close portrait of a red boat.” For an edit, anchor the change to the supplied reference and say what stays untouched. Do not recast the whole scene as a new illustration.

> In the attached kitchen photograph, change only the cabinet doors from green to matte blue. Keep the handles, tile, daylight and framing as photographed.

If the target tool cannot see the reference image, tell the user which file to attach. Do not claim to have inspected an image you cannot see. For tools such as Midjourney, Stable Diffusion, DALL-E or SeeDream, preserve requested composition without guessing version flags. With ComfyUI, use the conditioning inputs the actual graph exposes. A workflow with no negative-conditioning input does not need an invented negative prompt, sampler or new node.

**Video.** For Sora, Runway, Kling, LTX or Dream Machine, describe the sequence of events. One continuous eight-second shot must not turn into an eight-second montage. If the supplied first frame must match, identify it as an input. Example: “Begin on the attached still. In one continuous shot, the cyclist crosses from left to right; the camera stays locked. End before the cyclist leaves the frame.” Keep runtime controls separate from the shot description.

**Speech and audio.** Keep a verbatim script distinct from performance notes so notes are not read aloud. For example, put “pause after the station name” outside the spoken line. Do not insert SSML, timestamps, or vendor-specific voice IDs unless the recipient supports them and the task needs them. For music or environmental sound, preserve requested duration, transitions and any silence.

**3D and games.** A concept render and a mesh for a game engine are different deliverables. With Meshy, Tripo or Rodin, preserve supplied scale, topology budget, rig pose and export format; do not make up a triangle budget. In Blender or Unity, distinguish the selected object from the whole scene. “Recolor the selected crate” does not authorize replacing every material that happens to share its name.
