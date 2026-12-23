# Screen Recorder for AI

Show Claude what is on your screen instead of describing it. Screen Recorder for AI opens a recorder in your browser, lets you record a tab or window with optional microphone narration, and gives Claude the parts you approve so it can give feedback in the same conversation.

## What it does

1. Ask Claude to **open Screen Recorder**. Claude gives you a private link to your recorder. In the Claude desktop app, Claude can also open it in a tab beside your chat. If recording isn't available in that tab, choose **Record in your browser** there.
2. Choose a tab or window to record. Narrate if you like; speech is transcribed to English on your device.
3. Stop, review the screen overview and edit the transcript. Nothing is shared until you approve it and select **Share recording**.
4. Claude reviews the approved transcript and screen overview. While the recorder stays open, Claude can ask for still images at specific moments of your recording.

Works in Claude, Claude Code and Cowork on a desktop or laptop browser that supports tab or window capture (for example Chrome or Edge).

## What this plugin contains

- `skills/open-screen-recorder/SKILL.md`: instructions telling Claude how to open the recorder, wait for your approval and review the recording.
- A connection to the hosted Screen Recorder service at https://screenrecordforai.com/claude/mcp. Nothing runs on your computer.

## Account and sign-in

Adding the plugin doesn't connect the recorder by itself. The first time, open the plugin's **Connectors** tab in Claude, connect Screen Recorder and sign in at screenrecordforai.com (Google or an emailed link/code). If you ask for the recorder before that, Claude shows you where to go. A free monthly recording allowance applies; your usage and limits are shown on your account page.

## Data handling

- The full video and microphone audio stay on your device. Raw video and audio are never uploaded.
- When you approve sharing, the service receives your reviewed transcript, optional question, overview images and timing information, plus still images Claude requests at specific moments.
- Shared context expires from the service 30 minutes after you first share it.
- Service providers: Cloudflare (hosting), Supabase (accounts), Resend (sign-in email).

## Tools

`open_screen_recorder`, `get_recording_status`, `wait_for_recording`, `inspect_recording_segment`, `close_recording` and `get_account_usage`.

## Links

- Website: https://screenrecordforai.com/
- Support: https://screenrecordforai.com/support
- Privacy policy: https://screenrecordforai.com/privacy
- Terms: https://screenrecordforai.com/terms
