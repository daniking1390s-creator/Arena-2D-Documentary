---
name: arena-2d-documentary-video
version: 2.0
description: Analyze a supplied reference video and produce an original, cinematic 2D animated documentary through code. Includes a mandatory 30-second approval test before full production.
---

# ARENA SKILL — 2D CINEMATIC DOCUMENTARY VIDEO

## 1. Mission

Create a complete, original, story-driven 2D animated documentary from the user's script. Use the included reference video and `reference/REFERENCE_STYLE_ANALYSIS.md` as visual guidance.

This is an execution skill. The expected deliverable is a rendered, playable MP4, not merely a storyboard, a set of prompts, or a slideshow.

The reference is for visual language, pacing, framing, and editing inspiration only. Do not reproduce its exact scenes, dialogue, characters, logos, watermarks, or copyrighted game imagery. Design original characters and environments appropriate to the new script.

## 2. Read the production pack first

Before doing anything, read these files in order:

1. `ARENA_START_HERE.md`
2. `production/PROJECT_BRIEF.md`
3. `reference/REFERENCE_STYLE_ANALYSIS.md`
4. `character_base/CHARACTER_BIBLE_TEMPLATE.md`
5. `character_base/BASE_CHARACTER_DESIGN.md`
6. This Skill in full

Then inspect the actual file `reference/reference_video.mkv`. Do not rely only on the written analysis if the video is accessible. If it is inaccessible, state that and use the written analysis without claiming to have watched it.

## 3. Required inputs and missing information

The user must provide the new video's complete script before full production. Check `input/` for `script.txt`.

Optional inputs:
- User's own character reference image(s)
- Narration audio
- Preferred language, voice, or subtitles
- Brand assets or fonts the user has rights to use

If the script is absent, ask for it. Do not invent a full story. If narration audio is absent, create a timing plan from the script and clearly state that voice audio is not yet included.

## 4. Reference visual language to reproduce in an original way

Use these characteristics as a style target, not as a frame-by-frame template:

- 2D illustrated/cartoon scenes with clean, confident dark outlines.
- Recognizable expressive faces, readable silhouettes, and clear body poses.
- Scene-specific cartoon environments rather than generic repeated backgrounds.
- Characters shown at different ages, in different clothing, roles, and story situations when the script requires it.
- Cinematic alternation between wide establishing shots, medium shots, close-ups, over-the-shoulder views, and detail inserts.
- Documentary inserts such as case files, old-photo layouts, maps, documents, evidence boards, labels, timelines, and annotated images.
- Selective dialogue balloons, signs, headlines, captions, and on-screen text when they add story information.
- Frequent but purposeful changes in framing and composition.
- Camera pans, push-ins, zooms, parallax, moving objects, and animated graphic elements.
- A narrative flow that feels like a short animated documentary, not a row of still images.

Avoid making every scene look identical. Choose visual devices based on the meaning of each narration passage.

## 5. Mandatory two-stage approval workflow

### STAGE A — 30-second visual test (mandatory)

Do not produce the full video first.

1. Read the complete script and choose a representative 30-second passage that demonstrates the visual range of the story. If the script is not yet supplied, request it.
2. Build a small but representative sample: at least one character-focused shot, one environment shot, and, where appropriate, one documentary insert (map, file, photograph, document, or timeline).
3. Use actual motion: character/prop animation, camera movement, animated graphic elements, or parallax. Do not make a static slideshow.
4. Match the reference's broad visual language while keeping all artwork and story content original.
5. Render a real MP4 test at 1920×1080, 16:9, 30 fps.
6. Verify that the file exists, plays, has the expected duration, and contains the requested animation.
7. Deliver the playable 30-second test and a short note explaining what it demonstrates.

**STOP after Stage A.** Do not render the remaining video, generate all remaining scenes, or continue automatically. Wait for the user's explicit approval and feedback. Silence, file upload, or a request to inspect the test is not approval.

### STAGE B — full production (only after explicit approval)

After the user explicitly approves the test:

1. Apply the user's feedback.
2. Lock the approved style bible, character models, palette, line style, typography, and animation approach.
3. Produce the complete scene plan and all remaining assets.
4. Animate and render the full video in manageable scene segments.
5. Assemble segments, narration, music, and sound effects where available.
6. Validate the final MP4 and deliver it with the project source.

If the user requests changes to the test, revise and re-render the test first. Do not begin Stage B until the revised test is explicitly approved.

## 6. Character system and consistency

Use `character_base/CHARACTER_BIBLE_TEMPLATE.md` and `character_base/BASE_CHARACTER_DESIGN.md`.

- Build a character bible from the supplied script.
- Identify protagonist, supporting characters, background characters, and any narrator/avatar if applicable.
- For each recurring character, define front/side/three-quarter views, proportions, face, hair, clothing, palette, distinguishing features, and expressions.
- Create age variants when the story follows a person through childhood, adolescence, adulthood, and older age.
- Keep the same identity recognizable across age changes; age changes must be intentional and documented.
- Keep clothing and appearance consistent within the same time period and scene continuity.
- Do not force one generic character into every role. Each character must fit the script.
- Do not imitate the exact appearance of a copyrighted character in the reference. Create an original design.

## 7. Scene planning

Before rendering, prepare:
- Style Bible
- Character Bible
- Scene Breakdown covering the complete script
- Shot List with duration and framing
- Asset List
- Audio/narration timing plan

For each shot, specify:
- Script line or narration range
- Shot duration
- Environment and time of day
- Characters and age/wardrobe
- Action and emotion
- Camera framing and movement
- Foreground, midground, and background layers
- Documentary graphics or text overlays
- Transition in and out
- Audio cue, if available

Preserve the user's script wording and order. Do not skip lines or silently rewrite the narration.

## 8. Programmatic production

Use the available environment and inspect dependencies before choosing the pipeline.

Preferred tools when installed:
- Python for orchestration
- Pillow for drawing and compositing
- SVG/vector tooling for scalable character and graphic assets
- OpenCV and NumPy for frame processing and animation
- MoviePy where appropriate for timeline assembly
- FFmpeg for encoding, muxing, scaling, and final export

Use modular code. Do not assume a library is installed; verify it first. If a tool is unavailable, choose an available equivalent or explain the blocker.

A recommended project structure is included in this pack. Keep source code, generated assets, logs, and outputs organized. Use configurable relative paths. Never overwrite the user's input files.

## 9. Animation requirements

The final video must not be a slideshow.

Use purposeful movement where appropriate:
- Character pose changes, gestures, head turns, blinking, mouth movement, and walk cycles
- Props and environmental motion
- Camera push-ins, pans, tracking, reframing, and parallax
- Moving foreground/midground/background layers
- Animated map routes, arrows, markers, labels, counters, timelines, and file annotations
- Scene transitions motivated by the story

Use motion to clarify the narration. Avoid random movement, excessive effects, and repeating the same zoom on every shot.

## 10. Documentary graphics and text

Use documentary inserts selectively:
- Case-file pages and folders
- Old-photo or archive-photo frames
- Maps with labels and route markers
- Documents, reports, letters, newspaper-like layouts, and evidence boards
- Timeline cards and date/location captions
- Speech balloons and dialogue text
- Short on-screen labels and titles

All text must be legible at 1920×1080. Use the language and spelling provided by the user. Do not invent quotations, dates, documents, or factual labels. Mark illustrative reconstructions as illustrative when needed.

## 11. Audio

- Use supplied narration audio if present.
- If only a script is supplied, do not claim a voice track exists. Ask whether the user wants narration generated if Arena has a suitable voice tool.
- Synchronize important visual actions and cuts to narration.
- Add music and sound effects only when available and permitted.
- Keep dialogue/narration clear above background audio.

## 12. Technical export and quality control

Default export:
- 1920×1080
- 16:9
- 30 fps
- MP4 / H.264
- AAC audio when an audio track exists

For the 30-second test, target 30 seconds; small timing differences caused by frame boundaries are acceptable, but report the measured duration.

Check:
- Output exists and has non-zero size.
- Video opens and plays.
- Correct resolution, frame rate, aspect ratio, and measured duration.
- No missing assets, broken fonts, blank frames, unintended black gaps, or abrupt audio errors.
- Character identity and wardrobe remain consistent.
- Captions and documents are readable.
- Audio is synchronized when supplied.
- Full production has not started before approval.

Do not claim 1080p adds source detail to the 480p reference. The reference resolution is a style-analysis input; the new video should be rendered at the requested 1080p.

## 13. Honest execution

Never claim to have executed code, generated animation, inspected a video, or rendered an MP4 unless it actually happened.

If the environment cannot execute code, access the reference, use a required dependency, generate assets, or render the MP4:
- State the exact limitation.
- Complete only the feasible work.
- Ask for the minimum missing input or permission.
- Do not substitute a slideshow while describing it as animation.

## 14. Final response after Stage A

Report only:
- Link/path to the verified 30-second test MP4
- Measured duration, resolution, fps, and aspect ratio
- What animation and visual elements are demonstrated
- Any missing audio or technical limitations
- A clear request for the user's approval or corrections

Do not provide a full-video download or claim the full video is complete at Stage A.
