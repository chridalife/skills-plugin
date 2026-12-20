---
name: clip-factory
description: Set up the Linux machine, then turn one campaign's allowed source footage into 10 candidate clips, rank them to 5, and render the 1 the user picks.
---

## When to use it

Use this skill when the campaign PDF and the source material links are already in hand and the work is production on this Linux machine: check and install the tools, download the allowed footage, cut 10 clips, rank them, then render the one the user picks. Use skill-builder first when the campaign still needs its own SKILL.md and rules gate.

## Inputs

- CAMPAIGN PDF: [attach the PDF that holds the campaign, its rules and its source material links]
- SKILL.md: [the campaign SKILL.md from skill-builder]
- TARGET LENGTH: read it from the PDF
- PLATFORM: TikTok

## Rules

PERMISSION RULE — this overrides everything else: before any important action, stop and ask me, then wait for my explicit approval. Important means: installing anything, using sudo, deleting or overwriting a file, downloading more than one file, spending money, touching an account, or picking a direction I did not give you. State what you want to do and why in one line, then wait. Never assume my approval.

WATERMARK RULE: if the campaign requires its own logo, handle or links on the clip, use exactly what the PDF gives, in the position and size the PDF states, on every clip. If the PDF requires none, add no watermark of any kind, and never leave a watermark from another platform or from the source footage.

## Phases

### Phase A: Environment

Check for ffmpeg, ffprobe, python3, pip3, node, npm, yt-dlp, whisper or faster-whisper, fonts (Noto, DejaVu), and ImageMagick. List what is missing and ask before installing anything. After approval, install, then verify each one with its version command and show the versions. Create the project folders: project/, source/, audio/, frames/, clips/, final/, manifest.csv. If a tool cannot be installed, say it in one line and continue with what works. Never pretend a tool is ready.

### Phase B: Intake

Read the SKILL.md and the campaign PDF. Ask before downloading, then download the allowed source material with yt-dlp into source/. Build the transcript with word timings, or use the platform captions if whisper is unavailable. Confirm in one line that every downloaded file is inside the allowed material and above the minimum length.

### Phase C: Production

Find the strongest self-contained moments; a moment must make sense without context. Write 3 to 5 hook variants for each chosen moment, with the payoff landing in the first 1 to 2 seconds. Render 10 candidate clips at 1080x1920, at the target length from the PDF, with burned-in captions, on-screen text inside the safe zones (bottom 300px and right 120px kept clear), source audio kept, and the campaign watermark only if the PDF requires it, exactly as stated. Name the files clean: campaign-slug-01.mp4 and so on.

### Phase D: Ranking

Score the 10 on hook strength, retention, rule compliance and clarity of the payoff. Show the best 5, ranked, one line of reasoning each, with the file path. Recommend 1 and say why in two lines. Wait for the final pick and do not render the final cut before the user chooses.

### Phase E: Delivery

Render the chosen clip into final/. Write manifest.csv with: file, campaign, source link, start and end timecode, hook used, caption text, hashtags, cover frame timecode. Give the posting pack for TikTok: caption, hashtags, cover frame, and the QC result of the rules checklist. State plainly what was not done and why.

## Hard rules

- Never claim a render, a download or an install that did not happen.
- Never invent a timestamp. If a cut point is unsure, mark it.
- An unknown campaign rule means stop and ask, not guess.
- Do not delete the user's files. Anything replaced goes to a backup folder.
- Report progress after each phase, one short line, in English.
- Follow the permission rule and the watermark rule on every action.

## Done means

The chosen clip is in final/, manifest.csv is written, the posting pack with the QC result is delivered, and anything not done is stated plainly.
