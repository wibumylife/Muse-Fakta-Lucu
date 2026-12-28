# Daily Short Video Production

## Start from the settled format

- Check memory and any topic file for the series before building, and start from the last settled format for voice, colors, watermark, subtitles, cover, intro, outro and sound.

- Change only the delta the user named in a revision, and preserve every other settled choice without reopening it.

- Treat a terse brief as a full instruction when the direction is clear, and build the finished episode instead of asking for detail the settled format already answers.

- Ask one quick either or question only when a short request could mean two different builds, such as a new narrator voice versus new sound effects, or a separate cover file versus a cover frame inside the video.

- Honor exact wording, exact durations and exact placement literally, including a cover frame shown inside the video for a fraction of a second when the user asks for that.

- Apply style rules the user supplied for the chat during creation, and let the version the user chooses by ear or eye stand when it conflicts with those rules.

- Keep earlier versions reachable under their own filenames, and restore the exact version the user points at without arguing for a newer variant.

- Say so before building when a requested variant would not actually differ from what already exists, such as the same animation separated out as a standalone clip.

- Answer naming questions in a line or two, naming the element and its animation separately, then use the user's new term back in the next instruction.

## Build the episode around the narration

- Reuse the existing template project for the series when one exists, and keep the episode text in its data file or constant so the next episode changes content without rebuilding layout.

- Write the script to the requested duration with a clear hook, explanation, punchline and call to action, and lengthen the explanation rather than padding silence when the user asks for a longer episode.

- Generate or record the narration before finalizing the timeline, then build scene timing around the actual audio length so the delivered video is never a silent visual with sound missing.

- Keep narration clean and intelligible, and keep sound effects at the settled level and character from memory instead of softening or raising them beyond the delta the user named, because a softened trial can read as too quiet and force a revert.

- Deliver any background music or sound level trial as a separate variant instead of replacing the settled sound, and keep the original level reachable for an immediate revert.

- Audition voices with the same sample line and numbered options, and use genuinely different voices rather than speed or pitch variants of one voice presented as new voices.

- Mux the finished render with FFmpeg when audio or subtitle embedding needs it.

## Match sound to motion

- Take sound effect timing from the animation timeline itself rather than estimating by eye, so each sound lands exactly when its element appears or moves.

- Give every stagger appearing element its own small matched sound when the settled format calls for it, and check the count against the animated elements so none is silent by accident.

- Match the sound to the motion the user named, such as a soft air sound that follows a motion path or flow animation and fades out as the movement ends.

- Check memory for sounds the user already rejected for a given animation, and do not re-add them to later episodes or variants.

## Lay out for the platform safe zone

- Center each scene vertically inside the platform safe zone with breathing room from every edge, so content neither hangs at the top nor sits cramped against the sides.

- Keep the watermark and all text clear of the platform search bar, side buttons and caption area, and verify placement against those overlays rather than against the bare frame alone.

- Use one consistent font across scenes with uniform title sizes and a small set of weights, so typography does not scatter between scenes.

- Fill the closing call to action section with matching visual content instead of leaving it empty, and put any background pattern on the rearmost layer behind every element, only in the scenes the user asked for.

- When the user sends a screenshot of the posted video, inspect it critically against the safe zone and name the flaws you can see before any praise.

## Place subtitles in the safe area

- Generate subtitle timing from the narration when a local transcription tool is set up, then proofread every cue against the script before burning it in, because automatic transcription can join or mishear words.

- Keep cues simple and short, preferably one line, and split a long sentence into timed cues instead of shrinking text to fit.

- Place subtitles just above the platform caption area, low enough to stay clear of the main content and high enough that the platform caption does not cover them.

- Match the subtitle background shape the user asked for exactly, and remove the background entirely when the user asks for none instead of making a subtler version of it.

- Check word by word that every narration word appears in the subtitles, including short connective words that automatic timing tends to drop.

- When the spoken word is highlighted in an accent color, make the accent clearly distinguishable from the resting text at phone size, keep cue timing continuous with no flicker or gap between cues, and verify the highlight in rendered frames rather than trusting the subtitle file.

## Verify before delivering

- Probe the final file for resolution, frame rate, duration and an audio stream, and decode it fully so a silent, truncated or corrupt render never reaches the user as finished.

- Inspect frames from the cover, intro, each scene, a subtitle cue and the outro at full size or on a contact sheet, and check text fit, overlap, watermark placement and subtitle position in the actual render.

- Compare a requested visual change against the previous version in rendered frames, and make the change clearly visible when the first attempt reads as no change.

- Save every revision under a fresh descriptive filename so a cached earlier version cannot masquerade as the new one, and attach the finished file in the same message that says it is ready.

- Deliver an upload-sized file by default, checking the final file size against what the target platforms accept in practice, and keep any larger master apart from the upload copy.

- Embed the cover in the video file and also deliver it as a separate image, so a platform thumbnail does not fall back to a dark outro frame.

- Report the verified duration, file size and what changed in one or two short lines, and leave settled choices and unanswered offers out of the delivery message.

- While a render is still running, say plainly that it is still rendering and will be sent when it finishes, instead of promising it shortly for a multi-minute render.

## Recover from tool failures

- Read the project README before rendering with a tool that has a local workaround, such as a workspace cache script for a renderer that rejects the default cache or a small temporary directory.

- Treat a workaround that worked in one project as project specific, and verify it on the current render instead of assuming it applies everywhere.

- Pin a dependency only to a version verified with the installed tool, as with the transcription setup where a newer media library broke the pinned transcription version, and record the pin in the project requirements.

- Check what a failed render or transcription already produced before retrying, and keep partial output apart from the finished file.

## Keep a portable backup current

- When the user asks for a backup they can carry to another account, bundle a ready to paste opening prompt, the settled format including choices already rejected, the local production skill, a template episode, an example subtitle file, and the logo, intro and outro assets.

- Update that backup whenever the locked format changes, so another account starts from the current version rather than an older one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer two or three concrete variants when taste is the open question, such as voice, sound or subtitle style, and let the user pick by hearing or seeing them.

- Compare renderers on the same episode content and specification when the user wants a comparison, and include narration and subtitles in both versions when the settled format has them.

- Prepare next episode options only when the user asks for ideas or accepts an offer to prepare them, and present them as a short choice instead of deciding the topic for the user.
