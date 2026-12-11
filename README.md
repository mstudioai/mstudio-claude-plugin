# M Studio for Claude

M Studio turns a story into a finished film, and this plugin lets you make that film by talking to
Claude.

Describe the film you want, or paste a script, a screenplay or a single paragraph. Claude works in
your M Studio account to:

- write the script and break it into scenes and shots
- add your characters, so each face stays consistent from shot to shot
- draw a storyboard picture for every shot
- turn the pictures into video clips
- add voiceover, music and sound effects
- export the finished film as a video file

Everything Claude makes is saved in your normal M Studio account. Open the M Studio editor at
[mstudio.ai](https://mstudio.ai) at any time to change a shot by hand, then go back to the chat.
Work you do in the editor is visible to Claude too.

You stay in control. Claude tells you what it is about to make before larger runs, and you can ask
it to change, redraw or reorder any shot. You can disconnect Claude at any time in M Studio, under
Settings, then Connectors.

## Which AI models do the work

M Studio passes your request to other AI models, and those models write and make the film. Claude
in your chat only sends the request and reads back the result.

- **Writing.** M Studio's AI Director writes the film's plan, cast and shots. It runs on
  Anthropic's Claude models, on servers that Mstudio AI Inc runs.
- **Pictures, clips and sound.** Storyboard pictures, video clips, voices, music and sound effects
  are made by AI models that Mstudio AI Inc runs itself, and by models from outside providers,
  including OpenAI, Google and ByteDance, that M Studio calls for you.

Mstudio AI Inc runs every one of these calls. The models in use can change. In the M Studio editor, a
shot's version history names the model that made each picture and clip.

## What is in the plugin

- **The M Studio connector** (`.mcp.json`): the hosted server at `https://mstudio.ai/mcp`. You sign
  in with OAuth; the plugin holds no key or password.
- **The `make-a-film` skill**: the order of the work (brief, write, approve, cast, storyboard,
  clips, sound, export) and the rules that protect your plan, such as asking before a bulk run.

## Install

In Claude Code:

```
/plugin install mstudio --marketplace mstudioai/mstudio-claude-plugin
```

Then run `/mcp`, choose `mstudio` and sign in with your M Studio account in the browser.

On claude.ai and in the Claude desktop app, add M Studio from the plugin directory and sign in when
Claude asks.

## Try it

- "Make a 60-second film about a lighthouse keeper who finds a message in a bottle."
- "Which films do I have in M Studio?"
- "Draw the storyboard for my latest film."
- "Turn shot 1 of my latest film into a video clip."

## Plans and limits

Generation uses the plan and limits of the M Studio account you sign in with. A free account can
read its films but cannot generate. See [mstudio.ai](https://mstudio.ai) for plans.

## Support

- Documentation: https://mstudio.ai/mcp-server
- Support: https://mstudio.ai/support, or hello@mstudio.ai
- Privacy policy: https://mstudio.ai/privacy
- Terms of service: https://mstudio.ai/terms

M Studio is made by Mstudio AI Inc.
