---
name: open-screen-recorder
description: Record and narrate a tab or window with Screen Recorder for AI, then review the approved transcript and screen moments in the same conversation.
---

# Screen Recorder for AI

1. If the Screen Recorder tools are missing or ask for sign-in, follow **Not connected yet** below. Otherwise call `open_screen_recorder` once. Keep its pairing values (id, read token, client nonce) private for later tool calls.
2. In the Claude desktop app, open the recorder in a tab of Claude's built-in browser instead of the user's own browser:
   - Look for a `preview_start` tool whose full name begins with `mcp__Claude_Browser__` or `mcp__remote-devices__Claude_Browser__`, including among tools that load on demand. Call it once with `url` set to the exact `captureUrl`.
   - Use the `mcp__remote-devices__` one only when you know the user is in the desktop app, because it opens on their computer even if they are on the web or a phone.
   - Never open the recorder with Claude in Chrome. If there is no such tool, or the call fails or is declined, go on to the next step without retrying or mentioning it.
3. Reply with only these two lines, using the exact `captureUrl`. Give the link even if the tab opened, because the user may not see it:

   [Open your recorder](captureUrl)
   Record, then press **Share recording** and tell me here.

4. In Claude Code and Cowork, end your turn now without calling `wait_for_recording`. When the user says they shared, call `wait_for_recording` once with the same pairing. If it is still waiting, say "Not shared yet" in one line and end your turn.
   Elsewhere, call `wait_for_recording` with the same pairing and `waitSeconds: 10`, and repeat while it is waiting.
5. A recorder link works for 15 minutes. If it has expired, call `open_screen_recorder` again and give the new link the same way.

## Not connected yet

Adding the plugin does not connect the recorder, so a new user may have this skill without its tools. Look for `open_screen_recorder` first, including among tools that load on demand. If it is unavailable or needs sign-in:

1. If Claude is already showing a **Connect** button for Screen Recorder, ask the user to select it and sign in. Skip the next step.
2. Otherwise reply with only the lines for where the user is.

   In Claude chat, Cowork or the desktop app:

   Screen Recorder needs connecting once before you can record.
   Open [your plugins](https://claude.ai/customize/plugins), choose **Screen Recorder for AI**, then connect it on the **Connectors** tab and sign in with Google or email. It's free to start.
   Tell me here when it's connected and I'll open your recorder.

   In Claude Code in a terminal:

   Screen Recorder needs connecting once before you can record.
   Open the MCP server list, choose **screen-recorder** and sign in with Google or email. It's free to start.
   Tell me here when it's connected and I'll open your recorder.

3. End your turn. Do not offer another way to record or make up a recorder link.
4. When the user says it is connected, look for the tools again and start from step 1 at the top. If they are still unavailable, ask the user to start a new conversation and ask for the recorder there.

## Review

When the recording is ready, review the transcript and screen overview and give your feedback once. For a closer look at a moment, call `inspect_recording_segment` with the same pairing and time range. Say if anything could not be inspected. If a later status check finds no new recording, do not repeat the review.
