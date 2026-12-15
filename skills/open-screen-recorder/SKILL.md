---
name: open-screen-recorder
description: Record and narrate a tab or window with Screen Recorder for AI, then review the approved transcript and screen moments in the same conversation.
---

# Screen Recorder for AI

1. Call `open_screen_recorder` once. Keep its pairing values (id, read token, client nonce) private for later tool calls.
2. If you can open web pages in a built-in browser or side panel, open `captureUrl` there. Do not describe this step.
3. Reply with only these two lines, using the exact `captureUrl`:

   [Open your recorder](captureUrl)
   Record, then press **Share recording** and tell me here.

4. In Claude Code and Cowork, end your turn now without calling `wait_for_recording`. When the user says they shared, call `wait_for_recording` once with the same pairing. If it is still waiting, say "Not shared yet" in one line and end your turn.
   Elsewhere, call `wait_for_recording` with the same pairing and `waitSeconds: 10`, and repeat while it is waiting.
5. A recorder link works for 15 minutes. If it has expired, call `open_screen_recorder` again and give the new link the same way.

## Review

When the recording is ready, review the transcript and screen overview and give your feedback once. For a closer look at a moment, call `inspect_recording_segment` with the same pairing and time range. Say if anything could not be inspected. If a later status check finds no new recording, do not repeat the review.
