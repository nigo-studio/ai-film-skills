# AI Film Skills

Two Claude Code skills from the production pipeline behind [CROW LINE](https://www.youtube.com/@pixelgnarly), an AI-generated action film. These are the trimmed, general-purpose versions of the skills the pipeline runs on. Free to use.

| Skill | What it does |
|---|---|
| [`video-prompt-director`](.claude/skills/video-prompt-director/) | Turns a short scene direction into one rigorous, submit-ready prompt for Seedance 2.5 reference-to-video generation — reference role mapping, staged event script, camera and audio design included. |
| [`character-consistency`](.claude/skills/character-consistency/) | Keeps one character identical across every generated shot. Expands a short Character Brief into ultra-detailed prompts and builds a three-panel character sheet (bust-up / full body front / full body rear) to ride as an identity reference on everything. |

## Download

**[⬇ Download the ZIP](https://github.com/nigo-studio/ai-film-skills/archive/refs/heads/main.zip)** — or use the green **Code** button at the top of this page and pick **Download ZIP**. Unzip it anywhere.

With git instead:

```bash
git clone https://github.com/nigo-studio/ai-film-skills.git
```

## Set up

This repo is a starter kit — open the folder in Claude Code. That's the whole setup:

```bash
cd ai-film-skills
claude
```

The skills sit in `.claude/skills/` and a `CLAUDE.md` orients Claude, so both skills trigger automatically in this folder — no configuration needed.

To use the skills inside your own existing project, copy them into that project's `.claude/skills/` directory instead:

```bash
mkdir -p your-project/.claude/skills
cp -r ai-film-skills/.claude/skills/video-prompt-director ai-film-skills/.claude/skills/character-consistency your-project/.claude/skills/
```

(Copying them to `~/.claude/skills/` makes them available in every project on your machine.)

## Use

Just describe what you want in a Claude Code session; the skills trigger on matching requests. For example:

> Write a Seedance 2.5 prompt for this scene: a narrow alley, one body wide. One man takes down three pursuers, front to back. One take.

> I want to keep my character consistent across shots. Here's her close-up.

The skills write prompts only — you run the generations wherever you generate, and you pick the takes.

## Notes

- Prompts are tuned for Seedance 2.5 (new generation with reference images). Video editing and extension are out of scope.
- The character sheet method works with any image model that accepts reference images.
- These files are instructions for Claude, not tutorials — open them if you're curious how the sausage is made.

## Show us what you make

Post your results in the YouTube comments or open an issue here — we read them.

## License

[MIT](LICENSE)
