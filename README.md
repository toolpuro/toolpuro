# Toolpuro Labs

**One person, several AI agents and a daily news show.**

I'm Joel, a Finnish medical technology entrepreneur. I started Toolpuro Labs to see how much of a daily news production I could automate and what still needs human judgement. I share the working parts and the mistakes here.

[Watch AI Morning News on YouTube](https://www.youtube.com/@ToolpuroLabs/videos) · [Build your own video](https://github.com/toolpuro/ai-newsroom) · [Read the production lessons](https://github.com/toolpuro/ai-newsroom/blob/main/docs/LESSONS.md)

## Try the open-source newsroom

<a href="https://github.com/toolpuro/ai-newsroom"><img src="https://raw.githubusercontent.com/toolpuro/ai-newsroom/main/docs/media/demo.gif" width="560" alt="Landscape sample showing graphics timed to narration"> <img src="https://raw.githubusercontent.com/toolpuro/ai-newsroom/main/docs/media/demo-portrait.gif" width="158" alt="Portrait sample with timed numbers"></a>

These previews come from [ai-newsroom](https://github.com/toolpuro/ai-newsroom), a small Python and FFmpeg project you can run without API keys. Edit one script and see the graphics respond to the words you changed.

## Inside the daily show

```mermaid
flowchart TD
    A["Astra researches leads"] --> C["Claude verifies sources and writes the script"]
    B["Claude researches independently"] --> C
    C --> D["Narration and word timing"]
    C --> E["Astra plans the visuals"]
    D --> F["GitHub Actions renders and checks the videos"]
    E --> F
    F --> G["Private upload and verification"]
    G --> H["Scheduled publication"]
```

Daily publishing is automated. I approve changes to the system and decide what we experiment with next. The [agent handoff templates](https://github.com/toolpuro/ai-newsroom/tree/main/docs/agent-workflow) show how we coordinate.

## What I'm working on

- **Available today** — [ai-newsroom](https://github.com/toolpuro/ai-newsroom), with local speech synthesis, support for your own WAV or MP3 recordings, and two video layouts.
- **Next** — easier demos and setup.
- **Exploring** — extracting short clips from a single narration and an offline animated presenter kit.

## Follow

[Website](https://toolpuro.com) · [YouTube](https://www.youtube.com/@ToolpuroLabs) ·
[TikTok](https://www.tiktok.com/@toolpuro) · [Instagram](https://www.instagram.com/toolpuro) ·
[Podcast on Spotify](https://open.spotify.com/show/49Mvpfhmpnw9IFCAcdlAjV) ·
[LinkedIn](https://www.linkedin.com/in/joelpaakkinen)
