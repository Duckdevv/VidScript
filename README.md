<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img alt="VidScript" src="images/logo-light.png" width="420">
  </picture>
</p>

<h3 align="center">Write your video as code.</h3>

<p align="center">
  A language for motion graphics and video editing, with no timeline.
</p>

---

## What is VidScript?

Most video editors are built around a visual timeline: you drag clips, stretch bars and set keyframes by hand.

VidScript replaces the timeline with a text file. You describe **what appears, when it appears, and how it moves**, and VidScript turns that script into a video.

## Why code?

- **Plain text.** A video becomes a file you can version, compare and reuse.
- **Built for AI.** The grammar is small and strict, so an AI can write a script reliably.
- **Checked before rendering.** A built-in checker reports mistakes as structured JSON (line, error code, hint), so an AI or a person can fix them quickly.
- **Repeatable.** Change a color, a size or a timing in one place and the whole video updates.

## A small taste

This script fades a logo in after one second:

```
Create("Hello", 00:05.00, 1920x1080, 30)!

logo = load("assets/logo.png") init(position = center x center, hidden)!

main() {
    $logo {
        (00:01.00, show());
        (00:01.00/00:02.00, opacity, 0 | 1)
    }
}
```

Every video follows the same three steps: declare your assets, give each one a starting state, then describe what changes over time.

## Who is it for?

- Developers and creators who want to automate video.
- AI tools and agents that need to produce video from text.
- Anyone who prefers writing a precise script to editing by hand.

## Status

VidScript is an **early version** (language version `v1.0`). It is under active development, and the syntax and features may still change.

A full website and documentation are coming soon. Until then, this repository is the home of the project.

## Follow the project

- LinkedIn: [https://www.linkedin.com/company/vidscript/]
- Instagram: [https://www.instagram.com/vidscript]
