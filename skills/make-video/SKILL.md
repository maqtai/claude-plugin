---
name: make-video
description: Make a short narrated video with MaqtAi for TikTok, Instagram Reels, YouTube Shorts or YouTube. Use when the person asks for a video, a reel, a short, a TikTok, or a faceless video, or wants to post, edit or retry a MaqtAi video, or asks about their MaqtAi credits.
---

# Make a video with MaqtAi

MaqtAi writes the script, makes the pictures, narrates it and renders the video.
You use the `maqtai` tools. Every video costs credits from the person's MaqtAi
workspace, so the person agrees to each price first.

## Rules

- Never call a tool with `confirm: true` or `confirm_length: true` until the
  person said yes to that exact price, or to that exact post, in this chat. A yes to an earlier price or post
  does not count.
- Send `true` and `false` as booleans, never as text.
- Call `publish_video` only when the person asks to post. A post is public and
  goes out under their name.
- If a tool says the account needs a plan, give the person the billing link from
  that message. Do not try again.

## Steps

1. Get what you need. Ask only for what is missing:
   - The topic, in the person's own words.
   - The language of the narration, for example `en` or `ar`.
   - The length: 15, 30, 45, 60 or 90 seconds. This is a target, not a cut.
   - The shape: `9:16` for TikTok, Reels and Shorts, `16:9` for YouTube, or
     `1:1` for a square video.
   If the person does not care about a choice, leave it out and MaqtAi picks.
2. For a first video, call `get_credits`. Then call `estimate_video`.
3. If the person wants to see the script first, call `draft_video`. It is free.
   Show every scene. Change the scenes they ask for.
4. Call `create_video` without `confirm`. If you made a draft, pass its
   `scenes` with the changes, and the same topic, language, length, shape and
   style. If you leave out the scenes, MaqtAi writes new ones and the edits are
   lost. Show the details and the price. Wait for a yes. Then call it again with
   the same values and `confirm: true`.
5. Rendering takes a few minutes. Call `get_video` with the project id. When it
   is ready, give the person the download link.

## A topic that makes a good video

A good topic names one subject, the viewer, and what is at stake for that
viewer. "Why your sourdough is flat, for home bakers who gave up" gives MaqtAi
more to work with than "sourdough tips". Keep the person's words. Do not
rewrite their idea into your own.

## Other tools

- `edit_video`: change one scene of a finished video. Changing words is free.
  A new picture costs credits and is quoted first.
- `retry_video`: start a failed render again. If a cloned voice stopped it,
  pass a stock voice.
- `list_videos`, `get_stats`, `list_clones`, `list_series`, `create_episode`,
  `get_autopilot` and `set_autopilot` do what their names say. Each tool's own
  description has the details.
- `create_episode` makes a draft only. The person opens the show link and
  starts the render in the app.
