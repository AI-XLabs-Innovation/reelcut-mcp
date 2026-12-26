# ReelCut for Mac: MCP server set-up and tool list

ReelCut's MCP server ships inside ReelCut for Mac, a paid, closed-source app.
It only runs after you buy the app and sign in.
This repository holds the set-up docs and the tool list, not the server's code.

The server is the program at `/Applications/ReelCut.app/Contents/MacOS/reelcut-mcp`, installed with the app. There is nothing to build or install from here.

## What it is

ReelCut is a Mac editor for Reels, TikToks and Shorts. Your own Claude or ChatGPT edits in it through a local MCP server: cuts, captions, 226 built-in skills, sound and music, rendered on your Mac.

The server gives Claude Code, Claude Desktop or Codex 31 tools that read and change one edit plan: the transcript with word timings, the cut, captions, skills, sound, stills to look at, and the export, with no ReelCut window open. Open ReelCut and the same edit plays in a live preview, on a timeline you can change by hand.

The built-in skills are ready-made animations: your AI adds one by name, with your words in it, instead of writing it as code. 44 of them are showpieces that play like film shots: a stadium that spells your number with its cards, a banknote that burns, a title pressed out of clay. Most of those are real 3D, lit and drawn on your Mac. Watch [all 226](https://usereelcut.com/skills), or [the 44 big ones](https://usereelcut.com/skills/3d-animations).

![ReelCut's edit screen: a 14-second vertical reel of a woman in a cream sweater with a stat counting up to $9 (at $5 in this frame), and under it the timeline with rows for motion, text, video, voice, effects and music](docs/app-timeline-light.webp)

*An edit plan in the app: every title, stat, cut, sound and music block sits on the timeline, to move or trim by hand. Sample footage, made with AI.*

## Requirements

- macOS 26 or later on Apple silicon, and Claude on any plan or ChatGPT Plus or higher. Windows and Linux are coming soon.
- ReelCut for Mac, bought on [usereelcut.com](https://usereelcut.com/pricing) and installed in Applications (the commands below assume `/Applications/ReelCut.app`).
- Which plan each app needs: Claude Desktop works on any Claude plan, Claude Code needs Claude Pro or higher, and Codex needs ChatGPT Plus or higher. Your AI runs on your own plan, and what it uses counts against that plan.

**Price.** ReelCut for Mac is a lifetime licence: one payment, yours for life, with every update. The MCP server comes with it. A ReelCut plan also includes the app, while the plan lasts. Editing through the tools uses no ReelCut credits. Credits only pay for cloud extras you choose (such as cloud transcription, research, AI voices and music made to order), and each one gives its price before it runs. The current price is on [usereelcut.com/pricing](https://usereelcut.com/pricing).

## Connect it

The same steps, with each line to copy, are on [usereelcut.com/add-to-claude](https://usereelcut.com/add-to-claude). In each app, ReelCut's own button comes first; the settings to write by hand follow.

### Claude Desktop (the Claude desktop app)

Needs: Claude on any plan.

1. **Open ReelCut once and sign in.** Open ReelCut from Applications. In Settings › plan, choose “already paid? sign in with email” and use the email you paid with: ReelCut emails you a code, no password. That puts your purchase on this Mac.

2. **Add ReelCut to Claude.** In ReelCut, click connect your ai, then add to claude. Claude opens and shows its own Install button for ReelCut: click it. No settings file, no restart.

3. **Let Claude edit without asking each time.** Claude checks with you before it uses a connector’s tools. In Claude, open Settings → Connectors → ReelCut and set Read-only tools and Write/delete tools to Always allow. ReelCut still asks you before it spends credits or posts anything.

4. **Ask in a new chat.** ReelCut’s window can stay closed: Claude starts ReelCut’s tools on its own.

**By hand.** Prefer the settings file? Add the reelcut entry under mcpServers in ~/Library/Application Support/Claude/claude_desktop_config.json, then quit and reopen Claude:

```json
{
  "mcpServers": {
    "reelcut": {
      "command": "/Applications/ReelCut.app/Contents/MacOS/reelcut-mcp",
      "args": []
    }
  }
}
```

ReelCut’s own “connect by editing claude’s settings instead”, under for developers, does this for you and keeps a copy of the file as it was.

### Claude Code

Needs: Claude Pro or higher.

1. **Open ReelCut once and sign in.** Open ReelCut from Applications. In Settings › plan, choose “already paid? sign in with email” and use the email you paid with: ReelCut emails you a code, no password. That puts your purchase on this Mac.

2. **Add ReelCut to Claude Code.** In ReelCut, click connect your ai, open for developers and choose claude code: copy the command. ReelCut copies the line for wherever it’s installed and puts its seven editing skills where Claude Code looks for skills. Paste the line in Terminal, once. With ReelCut in Applications, it’s this:

   ```sh
   claude mcp add --scope user reelcut -- "/Applications/ReelCut.app/Contents/MacOS/reelcut-mcp"
   ```

3. **Ask in any Claude Code session.** ReelCut’s tools are in every Claude Code session from now on, wherever you start it. ReelCut’s window can stay closed.

**By hand.** Skipping the button? The line above adds the tools. This copies the seven skills too:

```sh
mkdir -p ~/.claude/skills && cp -R /Applications/ReelCut.app/Contents/Resources/Skill/. ~/.claude/skills/
```

Each time ReelCut opens, it brings those copies up to date.

### Codex

Needs: ChatGPT Plus or higher.

1. **Open ReelCut once and sign in.** Open ReelCut from Applications. In Settings › plan, choose “already paid? sign in with email” and use the email you paid with: ReelCut emails you a code, no password. That puts your purchase on this Mac.

2. **Add ReelCut to Codex.** In ReelCut, click connect your ai, then add to codex. ReelCut adds itself to Codex’s settings, keeps a copy of the file as it was, and puts its seven editing skills where Codex looks for skills.

3. **Ask in a new Codex chat.** Start a new chat in Codex and ask for the edit. ReelCut’s window can stay closed.

**By hand.** Skipping the button? Add this to ~/.codex/config.toml, the table ReelCut writes there:

```toml
[mcp_servers.reelcut]
command = "/Applications/ReelCut.app/Contents/MacOS/reelcut-mcp"
startup_timeout_sec = 30
tool_timeout_sec = 900
```

```sh
mkdir -p ~/.codex/skills && cp -R /Applications/ReelCut.app/Contents/Resources/Skill/. ~/.codex/skills/
```

### A first ask

The example from the set-up page:

> Make a 30-second reel from ~/Movies/my-take.mov. Open on my strongest line, cut the ums and long pauses, add captions, and show me a few frames before you export it.

## Tools

In ReelCut for Mac 0.3.45 (26 December 2026) the server lists 31 tools, grouped here by what they do. Ten of them only read, and are marked read-only in the tool list (MCP's `readOnlyHint`); the rest can make changes. `post` always shows the post first and waits for your yes.

Each line comes from the server's own tool description, the one your AI reads, shortened in places. "The creator" in it means you.

### Bring in and read

| Tool | Read-only | What it does |
|---|---|---|
| `import_video` |  | Import videos from this Mac as one project (several clips, one reel), or add clips to one. Also takes a YouTube link: the creator's own video, or one they're allowed to clip. |
| `list_projects` | yes | The creator's projects: id, clips and length, import status, current plan. |
| `organize` |  | Folders: move videos (ids or names) into one (made if new) or out; rename or delete one (videos stay). No folder: rename a video, or delete videos (on the creator's yes). |
| `get_transcript` | yes | A line per sentence, `[first–last] start–end text` (update_plan's word numbers), marked by how it was said. |
| `get_plan` | yes | A reel's edit: segments and words, title, captions, look, overlays, sound, platform, post caption, warnings, a retention check, who changed it last. |

### Cut and style

| Tool | Read-only | What it does |
|---|---|---|
| `update_plan` |  | Change the edit; only fields passed change. |
| `suggest_cuts` |  | Fillers and dead air in a word range (default all) as tightened segments; apply=true makes them the plan. |
| `suggest_looks` |  | Three looks from this reel's footage and words: one picture, why each fits, each one's update_plan args. |

### Many reels from one

| Tool | Read-only | What it does |
|---|---|---|
| `create_reels` |  | Clipping: several reels from one long video, each with its own title, hook text and segments. |
| `list_reels` | yes | A project's reels: number, title, length, hook, version. |
| `delete_reel` |  | Delete one reel (not reel 1); footage and other reels stay. |
| `make_hook_variants` |  | Hook tests for Instagram trial reels: 2–3 openings of the same reel, each its own reel sharing the rest. |

### On screen

| Tool | Read-only | What it does |
|---|---|---|
| `add_overlay` |  | Over the video, tied to a word to follow the edit: a counting stat, lower third, text card, image (logo, screenshot); hand-drawn marks, labels, keywords, emoji, stickers, an outline. |
| `add_scene` |  | Motion design for the moments that matter (kinetic type, mockups, charts, maps, collage, captions), timed to words. A built-in skill or saved one first, by name. |
| `add_broll` |  | B-roll: a clip over what's said, voice on. From the creator's own clips (free), a link or a file, or a search of TikTok and Instagram (1 credit, price first). Several at once; by id, swap or remove. |

### Sound and voice

| Tool | Read-only | What it does |
|---|---|---|
| `add_sound` |  | ReelCut's effects (`sound`, claim-free) and music (`music`), the real song (`song`), a trending bed (`bed`), music made to order (`compose`), an effect in code (`effect`) or by AI (`sfx`), or their own file (`path`, with rights). An effect on a `word` lands as said and follows the edit; a build-up peaks there. |
| `my_voice` |  | The creator's voice (add_sound say) and AI clone, only ever theirs, and made-up characters. |

### Look at it

| Tool | Read-only | What it does |
|---|---|---|
| `get_frames` | yes | Raw stills, before reframing: by word numbers or a clip's seconds, at most 6. |
| `preview_frames` | yes | Stills of the finished reel at output times, as exported, with the style check. |
| `study_video` | yes | Measure a reference video to copy its style: cuts, joins, motion, text (size, place, timing), palette, speech, sound, key frames, a recipe. |

### Finish and post

| Tool | Read-only | What it does |
|---|---|---|
| `export_video` |  | Render the MP4 (1080×1920; youtube 1920×1080) into ~/Movies/ReelCut, with an .srt for YouTube and Shorts. |
| `make_cover` |  | A 1080×1920 cover: the frame at `time` (seconds into the reel; an expressive face) under big title text, the hook's by default. |
| `make_thumbnail` |  | A thumbnail or cover from the footage; check the preview. |
| `open_in_app` |  | Show the creator a video in ReelCut, or a page. |
| `post` |  | Post an exported reel to the creator's accounts, now or later (even with the Mac closed). The first call previews; on their yes, confirm: true. |

### Research

| Tool | Read-only | What it does |
|---|---|---|
| `find_outliers` | yes | niche: videos far above account size; view hooks or creators. query: reels on a topic now, linked to offer their version. platform alone: trending now, free. |
| `trending_sounds` | yes | Trending on TikTok and Instagram now: uses, vibe, bpm, business-safe, the id for `add_sound` `song` (the real song); a bed: an original in its vibe. |
| `read_post` | yes | Read up to 5 public Instagram, TikTok, YouTube or X posts (views vs their median, opening, caption, sound, transcript), or a product page or site (facts, brand kit). |
| `watchlist` |  | Creators followed for ideas: list (default), add, remove, breakouts (recent posts far above their median), scout (an account's best posts vs the rest; 1 credit), similar (same niche and size, breaking out too). |
| `library` |  | Ideas, scripts, saved posts: list (default), get, save (no id: new), remove, score (a script's check before filming), start_project (for its footage), plan (item or project id on a date), calendar (date's month, open days). |
| `brain` |  | What ReelCut knows about the creator, on their Mac. |

## What else the server exposes

- **Instructions.** When your AI connects, the server sends a short editing playbook as its MCP instructions: the order an edit goes in (`import_video`, `get_transcript`, one `update_plan`, a check with `get_plan` and `preview_frames`, then `export_video` when you ask), and the rules for short videos, YouTube edits and the look.
- **Resources.** The motion guide, `reelcut://motion-guide` (Markdown), which your AI reads before writing a scene with `add_scene`, and each worked scene or chapter of it at `reelcut://motion-guide/{name}` (a resource template).
- **Progress.** Long exports report progress to apps that ask for it (MCP progress notifications).
- **Versions.** Every change to an edit is saved as a new version. Your AI is told to pass the version it last read (`expected_version`), so if you changed the edit by hand since, its call fails and it builds on your version instead of overwriting it.
- **No prompts.** The server offers no MCP prompts.
- **Transport.** Standard MCP over stdio. It shows no window or Dock icon. The app and the server share one library on your Mac, so an edit made through the tools is there when you open ReelCut, and `open_in_app` takes you to it.

![ReelCut's edit screen in dark mode: a man talking beside a podcast microphone in a 16:9 YouTube edit, with the header reading “v5 edited by claude just now”](docs/editor-youtube-dark.webp)

*Every change is a new version, and the header says who made the last one: "v5 edited by claude just now". Sample footage, made with AI.*

## Works with

Claude Code, Claude Desktop and Codex, each set up from ReelCut's connect your ai or by hand as above. claude.ai and the Claude phone app reach it through a private link ReelCut makes in the app, which you add in claude.ai as a custom connector (Settings › Connectors): ReelCut has to stay open on your Mac, your AI can't open files by path from there, so you drop the video into ReelCut, and anyone with the link can edit your videos, so keep it private. The server speaks standard MCP over stdio, so another app that starts a local MCP server by command may run it too, but ReelCut only sets up and tests those above.

What needs the app open: the live preview and hand editing, signing in, connecting posting accounts, your yes to cloud transcription, and the private link for claude.ai. With the window closed, transcribing runs on your Mac unless you've said yes to the cloud there.

## What is edited on your Mac, and what is sent

In the words of ReelCut's [FAQ](https://usereelcut.com/faq):

> **Does my video get uploaded anywhere?** ReelCut edits on your Mac and never uploads your video to edit it: voice clean-up, background removal and rendering all run there, and transcription can too, free. Some things do send something out, but only when you use them. Cloud transcription, the most accurate, costs credits and sends only the speech audio, never the video, once you’ve said yes. Studio sound sends only the sound of the part your reel uses to VEED’s Clean Audio, once you’ve said yes to its price, and nothing is kept there. Posting uploads the finished reel to Post for Me, ReelCut’s posting service, which publishes it. The AI clone sends your photo and your line to the service that makes the clip, and a sample of your voice to the voice service once you agree; saying lines in your voice or a ready-made one, or a dub, sends the words to say to Cartesia, the voice service. Music and sound effects made to order send their description to ElevenLabs, research sends the link or @handle you give it, and a picture search sends the words you search for to Pinterest’s search; the picture you pick comes straight from Pinterest to your Mac. Your ChatGPT or Claude sees the transcript and a few small stills, not the video files.

> **What does the AI see?** The transcript of your clips and a few small stills, so it can pick the hook and see where your face is. It doesn’t get the video files, and it all goes through your own ChatGPT or Claude account.

ReelCut's FAQ also says what usage counts the app sends, and that "Share usage stats" in ReelCut's Settings switches them off.

## Troubleshooting

- **Claude asks before every edit.** That's Claude checking before it uses a connector's tools, which it does by default. In Claude, open Settings → Connectors → ReelCut, and under Tool permissions set both Read-only tools and Write/delete tools to Always allow. ReelCut still asks you itself before it spends credits or posts anything. On a Claude Team or Enterprise plan, your admin may need to change it.
- **ReelCut doesn't show up in Claude Desktop after editing the settings file.** Quit and reopen Claude after adding the entry.
- **An export answers "Nothing was exported".** This Mac has used its free exports and your purchase isn't on it yet. If you've already paid, open ReelCut and sign in with that email, in Settings › plan; there is no sign-in from Claude Code, Claude Desktop or Codex. Editing, previews and everything else still work, and the edit is saved.
- **No sign-in code.** A code works once, for 15 minutes and 5 tries. Check spam, and use the exact address from checkout.
- **A long import or export.** Each call waits up to 45 seconds. A longer import carries on in the background and your AI checks back with `get_transcript`; a longer export carries on too, and calling `export_video` again with the same reel hands over the files.
- **ReelCut isn't in Applications.** The commands above assume `/Applications/ReelCut.app`. Run the server inside your copy with `--help` (it is `ReelCut.app/Contents/MacOS/reelcut-mcp`): it prints the `claude mcp add` line with its own path. ReelCut's "claude code: copy the command" also copies the line for wherever it's installed.
- **From claude.ai or the Claude phone app.** ReelCut can't open files on the Mac by path there. Drop the file into ReelCut, then work with it from there.

## Links

- Website: https://usereelcut.com
- Set-up for Claude Desktop, Claude Code and Codex: https://usereelcut.com/add-to-claude
- The MCP server: https://usereelcut.com/video-editing-mcp
- Pricing: https://usereelcut.com/pricing
- Questions: https://usereelcut.com/faq
- Official MCP Registry name: `com.usereelcut/reelcut`

## Licence

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). The ReelCut app and its MCP server are proprietary and not covered by that licence.

ReelCut for Mac is made by AI XLabs. ChatGPT and Claude are trademarks of their owners. ReelCut isn't affiliated with OpenAI or Anthropic.
