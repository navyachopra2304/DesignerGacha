# DesignerGacha

**Unstuck**: a capsule machine that gives designers a real product idea to design and build, like a strong portfolio project.

- `index.html` is the whole page. The 60 ready-made ideas ("the jar") are one list at the top.
- `api/idea.js` is a Vercel function that asks Claude (Sonnet 5.6) for a fresh idea. What each answer means, and the rules for a good idea (a product people come back to, for an everyday problem, in short words), are written at the top of that file. Ideas with invented statistics are refused and asked for again. A second, quick request to Haiku 5.5 checks typed answers. If it isn't set up or fails, the page uses the jar.
- "Copy project brief" is written by `briefFor` in `index.html`. It adds what makes the idea different, the main screens, the main user flow and 3 questions to ask real users. The problem in every idea is an assumption to check with real people, and the brief says so.
- The sketch on each card shows a person using the product. The people are under `WHO`, what the screen shows under `SCREEN`, and the object beside them under `OBJ`, all in `index.html`. The AI only picks names and two short notes. To add an object, add its name to `DOODLES` there and to `THINGS` in `api/idea.js`.
- Ideas saved or sent before this change still open, with the parts they had.

## Put it online with AI

1. In Vercel, import this repository. Keep the default settings.
2. In the project's Settings, Environment Variables, add `ANTHROPIC_API_KEY` with a key from the [Claude Console](https://platform.claude.com/). Never put the key in a file here.
3. Redeploy, so the function can see the key.
4. In the Claude Console, set a monthly spend limit. The limit of 30 ideas an hour per visitor is kept in memory, so it is approximate.

If cards say "From the jar" when the AI should be on, open the project's Logs in Vercel and search for `idea failed`. Each line gives the exact reason.

Opening `index.html` directly also works, using the jar only.
