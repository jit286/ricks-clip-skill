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

## License

MIT — see [LICENSE](LICENSE).

---

# Teacher Boy 2.5D Cinematic Character Lock V2
A Three.js kit for original faceless stories with a locked cartoon character family. See SKILL.md for workflow and requirements. The 5 contact sheets are reference evidence, not production assets. Existing inherited models and their license files are retained. Use `tools/character-preview.html` on a local static server to see neutral cast art. Run `node tools/check-lock.mjs` and `node tools/check-production-v2.mjs` for local logic checks. Render `videos/cinematic-lock-test-v2` with the supplied renderer once dependencies and GPU are available.
