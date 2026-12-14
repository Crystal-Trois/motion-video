[Français](README.fr.md)

# Motion video

A motion design video studio driven by Claude, packaged as a Claude Code plugin. You describe your film on a working page (an Artifact): your media and what to do with them, the media to generate, the sequence or mood of the film, transitions and animations. Claude shows you boards with animated excerpts to comment on, generates the media, writes a narration you can edit, suggests voices and subtitle styles, then renders the final MP4. You can then fine-tune the film by hand in HyperFrames Studio.

**Language:** the working page and the plugin instructions are written in French. You can chat with Claude in English, and the film itself can be produced in English or another language (a setting in the brief), but the buttons and labels of the page are in French.

Built by [Crystal Trois](https://crystal-trois.com), an AI transformation advisory firm working with investment funds, business leaders and executive committees.

Our other work:

- [Ideat-IA](https://ideat-ia.com): decision support from a panel of experts played by several AI models
- [Partie Adverse](https://partie-adverse.com): prepares an out-of-court settlement, with AI models confronting both sides of a dispute
- [Accessibility Sentinel](https://accessibility-sentinel.com): digital accessibility research and audits (RGAA and WCAG)
- [Tradeshow Video Player](https://video-player.crystal-trois.com): stand-alone video player for trade shows, museums and lobbies
- [Listen AI Pro](https://listen-ai-pro.com): meeting transcription with the AI of your choice

## Requirements

- A **Claude subscription** (Pro, Max, Team or Enterprise) and **Claude Code**: the Claude desktop app (Code tab) or Claude Code in a terminal.
- An **OpenRouter key** (images, video shots, music) and an **ElevenLabs key** (voice-over). These are paid services, billed separately from Claude.
- A Windows or Mac computer with about 2 GB of free space.

## 1. Install the required software

### Windows (PowerShell)

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Python.Python.3.12 -e
winget install --id Gyan.FFmpeg -e
winget install --id Google.Chrome -e
```

**Close PowerShell and open it again** (so the new programs are found), then:

```powershell
python -m pip install requests
npx --yes hyperframes skills
```

The last command installs the HyperFrames skills (the editing engine) for Claude.

If you do not have Claude Code on the command line yet:

```powershell
irm https://claude.ai/install.ps1 | iex
```

### Mac (Terminal)

Install Homebrew from brew.sh if needed, then:

```bash
brew install git node python ffmpeg
brew install --cask google-chrome
python3 -m pip install requests
npx --yes hyperframes skills
curl -fsSL https://claude.ai/install.sh | bash
```

## 2. Install the plugin

```bash
claude plugin marketplace add Crystal-Trois/motion-video
claude plugin install motion-video@motion-video
```

Then restart the Claude app (or relaunch `claude`).

## 3. Add your keys

Create a `.motion-video` folder in your home folder (`C:\Users\<you>\.motion-video\` on Windows, `~/.motion-video/` on Mac) with two text files, each holding only the key, on a single line:

| File | Key | Where to get it |
|---|---|---|
| `openrouter.txt` | OpenRouter | openrouter.ai, **Keys**, **Create Key**. Add credit and set a monthly limit on the key, for example $20. |
| `elevenlabs.txt` | ElevenLabs | elevenlabs.io, **Developers**, **API Keys**. Allow at least **Text to Speech**, **Voices** (read) and **User** (read). |

Never share these files or put them in a publicly synced folder.

Rough costs for a one-minute film: $0.05 per generated image, $0.40 to $0.60 per 5-second video shot, $0.08 for the music. The voice-over uses your ElevenLabs character quota. Claude states the cost before generating and warns you when a key is close to its limit.

## 4. Check the installation

In Claude, ask: "check the motion video installation". It prints one line per item (the output is in French: `OK` or `MANQUE`, meaning missing).

## 5. Use it

For example: "motion video: a 30-second film to present our pottery workshop". Claude creates the project in `Documents/Videos/` and gives you the link to the working page. At each step (brief, animated boards, generated media, narration, preview then final MP4), fill in or comment on the page, validate, then tell Claude you are done.

## Update

```bash
claude plugin marketplace update motion-video
claude plugin update motion-video@motion-video
```

## Contributing

To suggest an improvement or report a problem, open an issue on GitHub.

## License

[MIT](LICENSE). Third-party tools and services (HyperFrames, OpenRouter, ElevenLabs) have their own terms.
