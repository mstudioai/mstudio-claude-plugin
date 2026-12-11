---
name: make-a-film
description: Make or change a film in the user's M Studio account through the M Studio connector. Use when the user asks to write a script or screenplay into shots, draw a storyboard, keep a character's face consistent, turn stills into video clips, add voiceover, music or sound effects, or export a finished film with M Studio.
license: MIT
---

# Make a film with M Studio

M Studio turns a story into a finished film: script, cast, storyboard, video clips, sound and an
exported video file. This plugin connects Claude to the user's own M Studio account at
`https://mstudio.ai/mcp`. Everything made is saved in that account, and the user can open the
M Studio editor at any time to change a shot by hand.

The server's own instructions, sent when the connection starts, describe every tool in detail.
Read them and follow them. This skill gives the order of the work and the rules that protect the
user's plan.

## Connect

- In Claude Code, run `/mcp`, choose `mstudio` and sign in with the M Studio account in the browser.
- On claude.ai and in the desktop app, connect M Studio when Claude asks, and sign in.
- The account's plan decides what can be made. A free account can read its films but cannot
  generate. Call `whoami` first: it names the plan and what is left of it this period.

## The order of the work

1. **Brief.** A film starts from a real brief: the premise, the setting, the tone and the ending, or
   a pasted screenplay. When the user gives one line, ask for those details. Do not pad a short idea.
2. **Write.** `create_project` starts the film, and M Studio's AI Director writes its plan, cast and
   shots. Check `get_project` until the status is no longer "scripting", then read the shots with
   `get_film_plan` or `list_frames`.
3. **Approve.** Show the user the shots. Call `approve_film_plan` only after the user approves them.
4. **Cast.** Every person who recurs is a character with a reference picture. A face stays the same
   only when each shot's prompts mention the character by its token (for example `@char_16`).
   A user's own photograph comes in with `import_picture` and goes on the character with
   `set_character_picture`.
5. **Storyboard.** Draw one still first (`generate_frame_image`), show it, and agree on the look
   before the whole film. Look at stills with `look_at_shots` before you say they are right.
6. **Clips.** Turn approved stills into clips with `generate_frame_video`.
7. **Sound.** Add voiceover, music and sound effects (`generate_voiceover`, `generate_music`,
   `generate_sfx`). Read `list_audio_tracks` first, so you do not stack a second track on a shot.
8. **Export.** `check_export_readiness`, then `export_project`, then `wait_for_export`. Give the
   user the download link.

Generation is asynchronous: a generation tool returns a job id at once. Start the jobs you need,
then wait for all of them in one `wait_for_jobs` call.

## Protect the user's plan

- Most generation spends the user's plan. Before a bulk run (a whole storyboard, every clip, a full
  narration), say the most stills or clips it can make and wait for a clear yes.
- Fix words before you spend: prompts are edited with `update_frame` or `update_frames` at no cost.
- When a call answers that a limit is reached, tell the user what it says. Do not retry it.
- A failed job's error says what to change. Make that change before you generate again.
- Before `delete_project` or `delete_frame`, name what will go and wait for the user's yes. A deleted
  shot comes back with `restore_frame`.

## Show the work

Show only the film's own pictures and clips, never pictures from the web: the user would take them
for their film. When the `show_shots` tool is there, use it to show finished stills and clips.
