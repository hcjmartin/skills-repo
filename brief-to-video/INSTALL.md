# Installing brief-to-video

1. Install the skill, either way:
   - `npx skills add hcjmartin/skills-repo` and pick `brief-to-video`, or
   - copy this folder to `~/.claude/skills/brief-to-video/` (every workspace) or `<your project>/.claude/skills/brief-to-video/` (one project).
2. In the workspace you will run it from, create `.env` with `FAL_KEY=...`. You can also enter the fal key on the Brief page.
   Optional: `TAVILY_API_KEY` or `PARALLEL_API_KEY` (research), `JEV_API_KEY` (scoring), `BRIEF_TO_VIDEO_MIN_BALANCE` (a fal spend floor in dollars: paid calls are refused once the balance is at or below it; off by default).
3. Check the machine: `node <skill folder>/bin/brief-to-video.mjs doctor`
   Required: Node 22+ and ffmpeg. Recommended: Blender, yt-dlp, rsvg-convert, Python 3.11+ (technical validation).
4. In a local agent session with shell access (for example Claude Code) opened in that workspace:
   - `/brief-to-video new content for <topic>` opens the Brief page (local, `127.0.0.1` only);
   - `/brief-to-video path/to/brief.md --effort 2` runs headless;
   - `/brief-to-video brief1.md brief2.md --effort 2` runs several briefs in parallel.

Each run writes `runs/<runId>/` and exports `outputs/<brief>/final.mp4`, `traces.json` and `creative_rationale.json` in the workspace. Nothing is hosted.

**Cost:** generation calls fal and spends fal credit: about $0.60 to $1.60 a run at effort 1 to 2 in our tests, more at higher effort. Set `BRIEF_TO_VIDEO_MIN_BALANCE` if you want a hard stop.

Created during [No Slop Allowed](https://luma.com/x0qhqiyl), a 36 Labs × fal hackathon (28 November 2026), as Recliner: https://github.com/sneldao/recliner
