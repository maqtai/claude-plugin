# MaqtAi for Claude

Make short narrated videos for TikTok, Instagram Reels, YouTube Shorts and
YouTube without leaving your chat. Tell Claude your idea. MaqtAi writes the
script, makes the pictures, adds the voice-over and renders the video. The
plugin tells Claude to show you the credit price first and to spend nothing
until you say yes.

You need a [MaqtAi](https://maqtai.com/?utm_source=claude_plugin&utm_medium=readme)
account on a paid plan.

## What you can do

- Make a video from a topic, in English, Arabic and other languages.
- Read and change the script, scene by scene, before you spend credits.
- Check the price of a video and your credit balance.
- Collect the finished video and its download link.
- Change one scene of a finished video, or retry a failed one.
- Post a finished video to your connected TikTok, YouTube, Instagram or
  Facebook account, only when you ask.
- Set up the next episode of a series, and turn autopilot on or off.

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add maqtai/claude-plugin
/plugin install maqtai@maqtai
```

Then sign in:

1. Run `/mcp` and choose the MaqtAi server (`plugin:maqtai:maqtai`).
2. Choose **Authenticate**. A MaqtAi page opens in your browser.
3. Sign in to MaqtAi. Check the workspace name and your credit balance.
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

To stop, uninstall the plugin. To end the sign-in at once, change your password
in MaqtAi **Settings**. If you sign in with Google, use **Forgot password?** on
the MaqtAi sign-in page. This also signs you out of MaqtAi on all your devices
and all your assistants. If you do neither,
the connection ends by itself 90 days after you press **Allow**. Then you sign
in again.

## Costs

Videos cost credits from your MaqtAi workspace. Claude shows the price before
each video, each paid edit and each retry. It also shows the price before it
turns autopilot on or changes how many videos autopilot makes each week. Then
it waits for your yes. Drafting a script and posting a video cost no credits.

## Privacy and support

- Privacy policy: https://maqtai.com/privacy
- Terms: https://maqtai.com/terms
- Help: https://maqtai.com/help
- Support: info@maqtai.com

## License

MIT. See [LICENSE](LICENSE).
