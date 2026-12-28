# DesignerGacha

**Unstuck**: a capsule machine that tells designers what to build next, as a fun side project with AI.

- `index.html` is the whole page. The 60 ready-made ideas ("the jar") are one list at the top.
- `api/idea.js` is a Vercel function that asks Claude (Sonnet 5.6) for a fresh idea. What each answer means, and the 4 tests an idea must pass, are written at the top of that file. A second, quick request to Haiku 5.5 checks typed answers. If it isn't set up or fails, the page uses the jar.
- The sketch on each card comes from a library in `index.html`: the names are under `DOODLES`, and how each one is drawn is under `OBJ`. The AI only picks a name, an action and two short notes. To add a drawing, add its name to the list in `api/idea.js` too.

## Put it online with AI

1. In Vercel, import this repository. Keep the default settings.
2. In the project's Settings, Environment Variables, add `ANTHROPIC_API_KEY` with a key from the [Claude Console](https://platform.claude.com/). Never put the key in a file here.
3. Redeploy, so the function can see the key.
4. In the Claude Console, set a monthly spend limit. The limit of 30 ideas an hour per visitor is kept in memory, so it is approximate.

If cards say "From the jar" when the AI should be on, open the project's Logs in Vercel and search for `idea failed`. Each line gives the exact reason.

Opening `index.html` directly also works, using the jar only.
