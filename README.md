# MaqtAi for Claude

![MaqtAi for Claude: ask Claude, get a finished video](assets/hero.jpg)

You have the idea. What you do not have is the time to write a script, find
pictures, record a voice-over and fix captions. With MaqtAi in Claude, you
describe the video in a chat and say yes to the price. A few minutes later you
get back a finished video, ready to post to TikTok, Instagram Reels, YouTube
Shorts or YouTube.

MaqtAi writes the script, makes the pictures, adds the voice-over, the motion
and word-by-word captions, and puts it all into one video. You never have to
show your face or record your voice, unless you want to.

You need a [MaqtAi](https://maqtai.com/?utm_source=claude_plugin&utm_medium=readme)
account on a paid plan.

## For content creators

- **No more blank page.** Give Claude a topic and MaqtAi writes the script. Or
  paste your own script, and MaqtAi uses your exact words.
- **See every scene before you pay.** Ask for the scenes first. You get each
  spoken line and each picture idea for free. Change what you want, then say
  "make it".
- **Post often without burning out.** Turn on Autopilot, pick how many videos a
  week, and add topics to its queue. It can post for you or wait for your
  approval.
- **Keep a story going.** For a series you built in the app, Claude sets up the
  next episode as a draft, with the same cast and look. Open the show in the
  app to check the draft and start the render.
- **Sound like you, or look like you.** With a clone from Clone Studio, MaqtAi
  narrates in your own voice or puts you on screen. Or choose a stock presenter.
- **Find your look.** Ask for a visual style, such as cinematic, anime or
  watercolor.
- **Fix one scene, not the whole video.** Changing a line in a finished video is
  free, within a daily limit and until the edit date that Claude tells you. A
  new picture is priced first.

## For businesses

- **Turn what you sell into a video.** Describe your product or service and who
  it is for. MaqtAi writes the script and renders the video in a few minutes.
- **Speak your customers' language.** Narration in more than 50 languages,
  Arabic and English included.
- **The right shape for each platform.** Vertical 9:16 for Reels, TikTok and
  Shorts, horizontal 16:9 for YouTube, or square 1:1.
- **Post where your customers are.** Claude posts to your connected TikTok,
  YouTube, Instagram and Facebook accounts. It shows you the video, the caption
  and who can see the post, and it posts only when you say yes.
- **Know what you spend.** Claude tells you the credit price before every video
  and checks your balance. Ask "How am I doing?" to see videos made, credits
  spent and posts per platform.

## Every video includes

- A script written for your topic, or your own words.
- Pictures for each scene, with motion.
- A voice-over in a stock voice, or in your cloned voice.
- Word-by-word captions, so the video works with the sound off.
- A length of 15, 30, 45, 60 or 90 seconds when you make it from Claude. The
  length is a target: the video runs as long as the narration needs.

## Try saying

- "Make me a 30 second vertical video about winter skincare tips."
- "Show me the scenes first."
- "Use these exact words: ..."
- "Make it in Arabic."
- "Put a presenter on screen."
- "How much would a 60 second video with a presenter cost?"
- "Post it to my YouTube."
- "Turn Autopilot on and make it 3 videos a week."

## Set up once in the app

A few things need the MaqtAi app one time. After that, Claude can use them.

- Connect your social channels on the Integrations page.
- Make a clone in Clone Studio.
- Build a new series on the Series page.
- Set the Autopilot post times, channels and privacy, and choose whether it
  posts by itself or waits for your approval.

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add maqtai/claude-plugin
/plugin install maqtai@maqtai
```

If Claude Code asks you to run `/reload-plugins`, run it. You do not need to
restart Claude Code.

Then sign in. You need a MaqtAi account on a paid plan.

1. Run `/mcp` and choose the MaqtAi server (`plugin:maqtai:maqtai`).
2. Choose **Authenticate** (or **Re-authenticate**, if Claude Code shows it).
   A MaqtAi page opens in your browser.
3. Sign in to MaqtAi. Check the workspace and your credit balance. If you have
   more than one workspace, choose one in the **Workspace** list.
4. Press **Allow**.

Now ask Claude for a video, for example: "Make a 30 second vertical video in
Arabic about three mistakes new coffee shop owners make."

## What this plugin contains and sends

The plugin runs no program on your computer. It contains:

- An address for the MaqtAi connector: `https://maqtai.com/api/v1/mcp`.
- One skill that tells Claude how to brief a video, and to get your yes before
  it spends credits or posts.

When you use it, Claude sends your requests (topics, scripts and your choices)
to MaqtAi, with the sign-in token that you approved. The token works only for
the MaqtAi tools and only for the workspace that you approved.

To stop Claude Code from using MaqtAi, open **Settings** in MaqtAi and go to
**Connected assistants**. Each row is one connection to one workspace. On the
row that you want to end, press **Disconnect**. Then press **Disconnect** again
in the box that opens. Do this for each connection that you want to end. The
connection ends at once. Claude Code can no longer make
videos in that workspace or see its videos and credits. To use it again,
follow the sign-in steps above.

To remove the plugin too, run `/plugin uninstall maqtai@maqtai`. This alone does
not end the connection in MaqtAi.

A connection also ends when you change or reset your MaqtAi password, and 90
days after you press **Allow**. To use MaqtAi again after that, follow the
sign-in steps above.

## Costs

Videos cost credits from your MaqtAi workspace. Claude shows the price before
each video, each paid edit and each retry. It also shows the price before it
turns Autopilot on or changes how many videos Autopilot makes each week. Then
it waits for your yes. Drafting a script and posting a video cost no credits.

## Privacy and support

- Privacy policy: https://maqtai.com/privacy
- Terms: https://maqtai.com/terms
- Help: https://maqtai.com/help
- Support: info@maqtai.com

## License

MIT. See [LICENSE](LICENSE).
