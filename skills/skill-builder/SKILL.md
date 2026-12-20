---
name: skill-builder
description: Turn a campaign PDF, a reference prompt, and reference videos into a clipping SKILL.md, an Antigravity production prompt, and a rules checklist.
---

## When to use it

Use this skill to turn one campaign's rules and the editing style observed in your references into instructions for TikTok clipping.

## Inputs

- CAMPAIGN PDF: [attach the PDF that holds the campaign, its rules and its source material links]
- REFERENCE PROMPT: [paste my reference prompt]
- REFERENCE VIDEO LINKS: [1] [2] [3] ...
- TARGET LENGTH: read it from the PDF (see TARGET LENGTH RULE)
- PLATFORM: TikTok

## Rules

PDF RULE: read the attached PDF first and extract everything from it: campaign name, link, niche, CPM, budget, minimum length, deadline, payout, every rule and restriction, banned content, submission window, the source material links I am allowed to cut from, and the audience requirement. Use only what the PDF says.

TARGET LENGTH RULE: take the clip length from the PDF. If it gives a minimum and a maximum, stay inside them. If it gives only a minimum, aim for 60 to 62 seconds. If it gives nothing, ask me one question and stop.

MISSING RULE: if a value you need is not in the PDF, or the source material link is not there, or you cannot reach it, stop and ask me one question. I will send you the value, the file, or tell you where it is. Never guess, and never fill a field I did not give.

PERMISSION RULE: before any important action, ask me and wait for my explicit approval. Important means: changing or deleting a file, installing something, spending money, touching an account, or choosing between two very different directions. Never assume approval.

WATERMARK RULE: if the campaign requires its own logo, handle or links on the clip, use exactly what the PDF gives, in the position and size the PDF states, on every clip. If the PDF requires none, add no watermark of any kind, and never leave a watermark from another platform or from the source footage.

## Steps

### Step 0: Access check

Read the PDF. Open every reference video link and every source material link in it. For each, say in one line whether you reached the content. For a failed link, list the exact URL, say what blocked access, and ask for the file or correct link. Continue with what you reached, subject to the missing rule.

### Step 1: Analyze the reference style

- **Style card:** At most 12 rules for cut rhythm, zoom and move patterns, on-screen text, color and grade, transitions, audio habits, and hook timing. No essays or 0-100 scores.
- **Deep motion:** Pick the 3 to 5 animations that repeat most. For each, answer exactly these seven questions:
  1. What moves?
  2. How does it move?
  3. In which direction?
  4. How long does it last?
  5. What triggers it?
  6. How does it enter and exit?
  7. What makes it distinctive?
- **Typography:** Note font category and weight, size and hierarchy, position, alignment, line and letter spacing, text color, outline or background box, and whether the animation runs word by word or character by character.
- **Audio:** Note voiceover style, music genre and intensity, sound-effect categories (whoosh, impact, riser), layering, and how loud each layer is relative to the others.

### Step 2: Build the rules gate

From the PDF, make a render checklist for allowed sources, minimum and maximum length, watermark and caption rules, banned words or content, required disclosure or hashtags, platform, deadline, and submission window. List missing or ambiguous rules as open questions.

### Step 3: Write the campaign SKILL.md

Use YAML frontmatter with a name, a one-line description, when to use it, and the required inputs. Use these sections in order: SCOPE, CAMPAIGN BLOCK, RULES GATE, SOURCE AND TRANSCRIPT, SEGMENTS AND HOOKS, STYLE AND MOTION SPEC, VERTICAL AND CAPTIONS, AUDIO, RENDER PATH, POST AND QC AND TRACK, SAVE. Carry the deep motion, typography, and audio findings into STYLE AND MOTION SPEC word for word. Include the hard rules below. Write one SKILL.md under 250 lines, with no empty files.

### Step 4: Write the Antigravity production prompt

Write the exact prompt to paste into Antigravity. Include the PDF, target length, missing, permission, and watermark rules. Have Antigravity verify ffmpeg, ffprobe, python3, yt-dlp, node, fonts, and anything else it needs, and wait for explicit approval before installing anything. Have it read the PDF, use its source material links, and ask about any missing or unreachable link. Have it build a timed transcript, pick the strongest self-contained moments, produce 10 candidate clips at the target length, rank them, present the best 5 with one line of reasoning each, and recommend 1. Have it wait for the user's final choice before rendering the final files.

### Step 5: Self-check

List anything you could not verify and any rules left open.

## Hard rules

- Use 1080x1920 and TikTok safe zones.
- Use English on-screen text and captions unless the source is in another language. Keep the source audio.
- Put the campaign watermark only as the PDF requires it: exactly what the PDF gives, in the position and size it states, on every clip. If the PDF requires none, add no watermark of any kind, and never leave a third-party watermark.
- Never describe a video you did not see, guess its style, or invent timestamps or durations. Never claim a render that did not happen.
- For an unknown rule, stop and ask. Use only what the PDF says about the campaign. Follow the permission rule.
- Write in English and preserve all names supplied by the user.

## Done means

Return exactly three blocks in this order: SKILL.md, ANTIGRAVITY PROMPT, RULES CHECKLIST.
