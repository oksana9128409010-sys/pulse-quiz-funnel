# Cinetic Studio 3.1 — installation guide

This repository uses the [Cinetic Studio](https://github.com/Leonxlnx/cinetic) agent skill for motion-design and video-production tasks.

## Install for your coding agent

From this repository root:

```bash
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

For global installation in Codex CLI:

```bash
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

The skill package's canonical source is [skills/cinetic-studio](https://github.com/Leonxlnx/cinetic/tree/main/skills/cinetic-studio). Keep that complete folder intact when installing it manually in `.agents/skills/cinetic-studio/`.

**Note:** This file documents how to install the skill; it does not itself install the 37-file skill package into the runtime or make ChatGPT Projects load it automatically. Python 3.10+, FFmpeg, and additional dependencies may be required for local rendering. See upstream README and LICENSE.
