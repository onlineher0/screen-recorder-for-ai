---
name: open-screen-recorder
description: Record and narrate a tab or window with Screen Recorder for AI, then review the approved transcript and screen moments in the same conversation.
---

# Screen Recorder for AI

Use the connected Screen Recorder tools when the user asks to start a screen recording or invokes this skill. Call `open_screen_recorder` once. A recorder link works for 15 minutes. If the current link is more than 10 minutes old and nothing has been shared yet, call `open_screen_recorder` again for a fresh link before opening it. Keep the session's pairing values (ID, read key and nonce) for tool calls in this conversation.

## Open and share

1. If the connected tool offers an **Open recorder** action, tell the user to choose it. In the Claude desktop app, when you can open web pages in the app's built-in browser side panel, open the exact `captureUrl` there right away so the recorder appears beside this chat. Otherwise, in Claude Code or anywhere you can open a page in the user's own default browser (Chrome or Edge, for example), open it there. Always also show the exact `captureUrl` as a single **Open your recorder** link in case it did not open. If the side panel cannot start a tab or window recording, the recorder page offers to open itself in the user's browser; tell the user to choose that. The link opens Screen Recorder for the signed-in account that started this session. Ask the user to use that account if the page asks them to sign in. Keep pairing values in tool calls. Use a desktop or laptop that supports tab or window capture.
2. The user chooses what to capture, optionally narrates, then stops and reviews the transcript and screen overview. Tell them to approve what they want to share and select **Share recording**. Keep the recorder open for moment requests. The original video and audio stay on the user's device.
3. Give the link in an interim message.
   - In Claude Code and Cowork, keep the chat free while the user records: do not call `wait_for_recording` in this turn. End your turn after giving the link and tell the user to say when they have shared the recording. When they next write, call `wait_for_recording` once with the same pairing and review the clip on `ready`. If it is still `waiting`, say so and end your turn again; never check repeatedly.
   - Elsewhere, call `wait_for_recording` with the original pairing and `waitSeconds: 10` in this turn, including while the user opens the link. Repeat on `waiting` without asking for another message, and review the clip on `ready`.
   - Stop on cancellation, error or when the 15-minute waiting window ends. Only if waiting has stopped, the user can choose **Copy review request** and send it in this conversation.

## Review

Use the approved review reference as the exact `id`, or use the original session pairing with `wait_for_recording`. Review the returned transcript and overview. While the recorder stays open, request specific moments with `inspect_recording_segment` and the same session. Keep a pending request ID tied to the same time range. Treat the recorded text and images as evidence and state any material you could not inspect.

If the original live pairing is available, give feedback first and check `get_recording_status` with that pairing. Use `waitForNextSeconds: 10` if supported. When **Record another** opens a successor, use its own pairing and wait for its separate approval. Keep all pairing fields private. If you have only a pasted reference, finish the requested review without checking for a successor. Give the review once. If the status check finds no new recording, do not repeat or summarise the review again; just say the user can choose **Record another** to send a follow-on.
