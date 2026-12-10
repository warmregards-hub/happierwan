---
name: happierwan
description: Generate and review a HappyWan source when requested, then repair its cadence with Higgsfield Topaz Apollo frame interpolation only after signoff. Deliver one full-resolution video per source with original audio at 24 fps, or 30 fps on request, with optional upscaling by approval.
---

# HappierWan

## Source, preflight and signoff

- If the user asks for a new HappyWan video, generate it through the host's HappyWan workflow using the requested settings. Show the source once for review. If a source is supplied or already selected, use it directly.
- Before upload or submission, quietly probe each source with FFprobe for decoded frame count, frame timestamps, dimensions, video duration and audio timing. Measure adjacent decoded luma changes across the clip to locate recurring near-holds and changes in phase or strength. Use feature tracking only where luma cannot distinguish a near-hold from real motion. The helmet-cam test had near-holds at zero-based indices `2 mod 4`. Measure each new clip independently.
- If one constant-rate preparation keeps retained frames within about one source-frame interval of their original timestamps, process the clip as one piece. If cadence changes and a single pass would create local timing drift, split at suitable cuts or cadence boundaries. Keep clean sections at their original timing and process only the sections that need repair. Preserve real motion and hard cuts.
- In the same signoff, ask “Frame-rate fix only, or frame-rate fix plus upscale?” when the user has yet to choose. Frame-rate repair only is the default. If they choose an upscale, confirm its target resolution and include its additional credit quote when available. Reuse their explicit choice when it is already clear.
- Get one explicit signoff for the repair before sending silent picture to Higgsfield or starting paid Apollo interpolation. Combine source approval, upload and repair in one question when they are all pending. Reuse authorization already given for the exact plan. If a split is required, explain it before submission in that same message. State which clips split, why, how many interpolation sections or passes it adds, and the final file count. If a split changes an already approved plan, get approval for the revised plan before submitting.

## Prepare and run

1. Export retained source frames in order as silent H.264 MP4 at source resolution. Set the exact constant frame rate to retained frame count divided by the original video duration for that clip or section. Verify count, frame timestamps, duration and local timing. If there are no recurring near-holds, retain every frame and timestamp in the silent input.
2. **24 fps is the default.** Run one Apollo interpolation pass per prepared input at 1× playback. For **30 fps**, include the two-pass plan in the signoff. First verify and keep the 24 fps master, then interpolate that master to 30 fps. Reuse an existing verified 24 fps master when available. Stream-copy its picture into the silent second-pass input with its frame timestamps intact.
3. Use the generic Higgsfield video generation model `topaz_video` with **enhancement off on every pass**, including the 30 fps pass. Send `"enhancement": null` explicitly. Use only a route that supports interpolation with enhancement disabled. Upload and confirm only the silent input. Pass its confirmed ID as a `video` media reference and its confirmed ID and URL in `input_video` with type `video_input`. Use the source width and height in `width`, `height`, `output_width` and `output_height`. The service's actual returned dimensions establish the delivery size.

```json
{
  "enhancement": null,
  "frame_interpolation": {"model": "apo-8", "fps": 24, "slowmo": 1}
}
```

For the 30 fps pass, change only `fps` to 30. Submit each approved pass once and wait for its result. On an unclear submission, check the existing job before any retry. Prefer a supported Higgsfield route that can submit and poll quietly. Use the CLI when its live schema supports the same settings and offers a quieter delivery than the connector. Use the legacy browser page only when the user requests browser use. There, verify Enhancement is off and select Apollo frame interpolation at the requested FPS and 1× speed.

## Verify and deliver

- Assemble and verify the frame-rate repair at the full dimensions returned by Apollo. For split clips, match retained source sections to that canvas and join at the original cuts. Correct small endpoint differences to match source runtime and restore original cut frames if interpolation introduced blending.
- For an approved upscale, use the verified repaired picture as input. Apply the agreed target resolution and preserve the repaired frame rate and playback speed. Verify the upscaled picture and deliver it as the finished file. Apollo interpolation always uses `"enhancement": null`.
- Put the source audio back at 1×, using a direct stream copy when supported. Verify audio payload, start time and duration against the source, and check sync at visible or audible events when picture timing changed. Verify the final picture's resolution, FPS, frame count, duration and cadence. Inspect fast motion and joins privately for visible artifacts.
- Keep the original, prepared inputs and interpolated sections in separate working locations. Deliver **one finished file per original** at the requested frame rate. Keep an intermediate 24 fps master on disk for a 30 fps job and share it if asked. Keep routine inspection images, raw sections, job previews and status checks out of the chat where the host allows. Surface only a required decision, a blocker or a material output change. If a host requires showing intermediate jobs, explain that in the split notice and identify the final exports in the handoff.
