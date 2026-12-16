# ricks-clip-skill

An open-source agent skill for making **voice-first cinematic
vertical faceless story Shorts** with permanent 2.5D round-headed
stick-limb cutout characters in a rich 3D Three.js world — in the
style popularised by Ricks Clips-style story channels.

Start with [SKILL.md](SKILL.md) and `TEST-PROMPT.txt`. The kit
includes the locked character cast, Three.js scene kit, renderer
tools, guides, fonts, and example videos.

Requirements: Node 20+, Chrome headless shell with hardware WebGL,
and ffmpeg. See SKILL.md for install and the silent ten-second
visual gate test.

Unofficial and style-inspired only — not affiliated with or endorsed
by Ricks Clips. Make original stories; do not copy another
creator's scripts or videos. Bundled third-party assets keep their
own licences (see `models/LICENSES.md` and `fonts/`).

## Install

**Small download packages** (for Skills Manager upload, or when the
agent workspace has little free space):

- [ricks-clip-skill-core.zip — 158 KB](https://github.com/jit286/ricks-clip-skill/releases/download/v1.0/ricks-clip-skill-core.zip)
  — SKILL.md + kit + tools + guides + example scenes
- [ricks-clip-skill-lite.zip — 803 KB](https://github.com/jit286/ricks-clip-skill/releases/download/v1.0/ricks-clip-skill-lite.zip)
  — core plus character assets and the bundled model

The full repository is 4.6 MB including reference sheets and sample
audio.

One command, for Claude Code, Antigravity, Gemini CLI and other
agents that read the open Agent Skills format:

```bash
npx skills add jit286/ricks-clip-skill
```

### Claude

Claude Code (personal, all projects):

```bash
git clone https://github.com/jit286/ricks-clip-skill.git ~/.claude/skills/ricks-clip-skill
```

Or inside one project: clone into `.claude/skills/ricks-clip-skill` instead.
Then type `/skills` in Claude Code to check it loaded.

Claude app (claude.ai / desktop): download this repo as a ZIP
(**Code → Download ZIP** on GitHub), then in Claude go to
**Customize → Skills → + → Create skill → Upload a skill** and
upload the ZIP (code execution must be on in
**Settings → Capabilities**).

### Google Antigravity

Workspace (this project only):

```bash
git clone https://github.com/jit286/ricks-clip-skill.git .agents/skills/ricks-clip-skill
```

Global (all projects):

```bash
git clone https://github.com/jit286/ricks-clip-skill.git ~/.gemini/config/skills/ricks-clip-skill
```

Then invoke it with `/ricks-clip-skill` or just describe the task and
Antigravity picks it up.

### Gemini

Gemini CLI:

```bash
gemini skills install https://github.com/jit286/ricks-clip-skill.git
```

Then run `/skills reload` and `/skills list` inside Gemini CLI to
confirm it loaded. Add `--scope workspace` to install for the
current project only.

Gemini app / AI Studio chat: download this repo as a ZIP
(**Code → Download ZIP** on GitHub), upload the ZIP in the chat and
say "skill attached", then describe your task.

### If Gemini says the workspace is out of space

The full repository is 4.6 MB and even the core package needs
about 532 KB unpacked. If Gemini reports only a few hundred KB
free, do not keep retrying smaller downloads — rendering video
needs far more space than installing. Instead:

1. Ask Gemini to list the largest files in its workspace, delete
   temporary files, caches, old render outputs and old downloads
   (not installed skills or project files), and report how much
   space is free after cleanup. Aim for at least 100 MB free.
2. Then install the
   [core package (158 KB ZIP)](https://github.com/jit286/ricks-clip-skill/releases/download/v1.0/ricks-clip-skill-core.zip),
   or upload that ZIP directly in the **Skills Manager** UI, which
   bypasses the workspace disk limit.

Ready-to-paste message for Gemini:

```text
Your workspace is out of space. First clean it up:
1. List the largest files and folders in the workspace.
2. Delete temporary files, caches, old render outputs and old
   downloads that are not needed anymore. Do not delete installed
   skills or my project files without telling me.
3. Free at least 100 MB if possible, and tell me how much space
   is free after cleanup.
Then install this skill:
https://github.com/jit286/ricks-clip-skill/releases/download/v1.0/ricks-clip-skill-core.zip
Install the complete package with SKILL.md, kit/, tools/ and
guide/ intact, and confirm when it is installed.
```

## License

MIT — see [LICENSE](LICENSE).

---

# Teacher Boy 2.5D Cinematic Character Lock V2
A Three.js kit for original faceless stories with a locked cartoon character family. See SKILL.md for workflow and requirements. The 5 contact sheets are reference evidence, not production assets. Existing inherited models and their license files are retained. Use `tools/character-preview.html` on a local static server to see neutral cast art. Run `node tools/check-lock.mjs` and `node tools/check-production-v2.mjs` for local logic checks. Render `videos/cinematic-lock-test-v2` with the supplied renderer once dependencies and GPU are available.
