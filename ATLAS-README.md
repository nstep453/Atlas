# ATLAS – Adaptive SAT Preparation

A study app with a prioritized English and Math curriculum, lessons and practice quizzes, a Mistake Journal, a Desmos and regression lab, goal and countdown tracking, XP and levels, and an AI Mentor powered by Claude.

The site is static HTML. The AI Mentor talks to Claude through a small **Cloudflare Worker**, so your Anthropic API key is stored as a Cloudflare secret and is never visible to students. Deployment runs from **GitHub**: push a change and Cloudflare redeploys automatically.

## Files

```
atlas-sat-app/
├── atlas-public/index.html       the whole front end (must be named index.html)
├── atlas-src/atlas-worker.js     the /api/chat proxy that holds your key
├── wrangler.jsonc                Cloudflare config (this exact name is required)
├── atlas.dev.vars.example        template for local testing only
├── ATLAS-README.md               this guide
└── .gitignore                    keeps secrets out of GitHub (this exact name is required)
```

Two names can't carry "atlas" because the tools look for them by name: `wrangler.jsonc` and `.gitignore`. Inside `wrangler.jsonc`, the Worker is named `atlas-sat`, so it's easy to spot in your Cloudflare dashboard.

## How it works

```
Browser  →  POST /api/chat  →  Your Worker (adds the secret key)  →  Claude API
```

Student progress and the Mistake Journal live in each student's own browser (localStorage). Nothing else is stored on a server.

---

## Deploy from GitHub, step by step

### Before you start
1. A free **GitHub** account: https://github.com/signup
2. A free **Cloudflare** account: https://dash.cloudflare.com/sign-up
3. An **Anthropic API key** from https://console.anthropic.com (add credits, set a monthly spending limit under Limits, then create a key under API Keys). Copy it when shown. It starts with `sk-ant-` and appears only once.

### Step 1: Create the GitHub repository
1. On GitHub click **+** → **New repository**.
2. Name it `atlas-sat-app`. Choose **Private** if you don't want the code public (Cloudflare can still read it once you authorize it). Leave "Add a README" unchecked. Click **Create repository**.

### Step 2: Upload the project
Unzip `atlas-sat-app.zip`. Use either method:

**Option A: Git in a terminal** (recommended, since it handles hidden files like `.gitignore` correctly). Open a terminal inside the `atlas-sat-app` folder and run:
```bash
git init
git add .
git commit -m "ATLAS: first version"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/atlas-sat-app.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username. (Install Git first from https://git-scm.com if `git` isn't found.)

**Option B: GitHub Desktop** (no terminal). Install it, choose File → Add local repository, select the `atlas-sat-app` folder (create a repository if asked), commit, and click Publish repository.

Confirm on GitHub that you can see `atlas-public`, `atlas-src` and `wrangler.jsonc`. If you ever created a file named `.dev.vars`, it must **not** appear in the repository.

### Step 3: Connect the repository to Cloudflare
1. Cloudflare dashboard → **Workers & Pages** → **Create application**.
2. Choose **GitHub**. If asked, authorize the Cloudflare Workers & Pages app on GitHub and grant it access to `atlas-sat-app`.
3. Select the `atlas-sat-app` repository.
4. On the settings screen:
   - **Worker / project name:** `atlas-sat`. It **must exactly match** the `"name"` in `wrangler.jsonc`, or the build fails.
   - **Branch:** `main`
   - **Root directory:** leave as `/`
   - **Build command:** leave empty (there's nothing to compile)
   - **Deploy command:** `npx wrangler deploy` (the default)
5. Click **Deploy** (or Save and Deploy). Cloudflare builds and publishes the site. When it finishes you'll have an address like `https://atlas-sat.<your-subdomain>.workers.dev`.

The site works now, but the Mentor won't answer until Step 4.

### Step 4: Add your Claude key as a runtime secret
1. In **Workers & Pages**, click **atlas-sat**.
2. Open **Settings** → **Variables and Secrets** → **Add**.
3. Set **Type** to **Secret**, **Variable name** to `ANTHROPIC_API_KEY`, paste your key as the value, and save/deploy.

Important: use **Variables and Secrets**, not the separate **Build** → "Build variables and secrets" section. Build variables exist only while Cloudflare builds your site; the Mentor needs the key at runtime. Secrets persist across future deploys.

### Step 5: Test
Open your `workers.dev` address, complete onboarding, and message the Mentor. If it fails, open the Worker in Cloudflare and use **Logs** (or run `npx wrangler tail` locally while logged in) to see the error.

### Step 6: Update the site later
Edit a file, commit, and push to `main`:
- On GitHub: open the file, click the pencil, edit, and commit.
- Or locally: edit, then `git add . && git commit -m "describe change" && git push`.

Cloudflare rebuilds and redeploys in about a minute. Your secret stays in place. See build status under the Worker's **Deployments** and Builds history.

---

## Optional: test locally before pushing
1. Install Node.js (LTS) from https://nodejs.org.
2. Copy `atlas.dev.vars.example` to a new file named `.dev.vars` and put your real key after `ANTHROPIC_API_KEY=`. (`.gitignore` stops it from being uploaded.)
3. Run `npx wrangler dev` in the project folder and open http://localhost:8787.

## Protect your key and your budget
This app lets visitors trigger paid API calls.
1. **Set a spending limit** in the Anthropic Console. This is your most important safeguard.
2. **Rate limit `/api/chat`.** This requires a custom domain on your Cloudflare account: Worker → Settings → Domains & Routes → Add, then on that domain go to Security → WAF → Rate limiting rules and limit the URI path `/api/chat` to about 20 requests per minute per IP.
3. Already built into the Worker: same-origin check, capped message length and history, fixed reply length, and the system prompt kept on the server.
4. If a key is ever exposed, create a new one in the Anthropic Console, update the secret in Cloudflare, and delete the old key.

## Changing the model or the Mentor's personality
- **Model:** edit `"MODEL"` in `wrangler.jsonc` (default `claude-haiku-5-5`; try `claude-sonnet-5-5` for stronger tutoring). Commit and push.
- **Personality:** edit the `SYSTEM` text at the top of `atlas-src/atlas-worker.js`.

## Troubleshooting
| Symptom | Fix |
|---|---|
| Build fails with "name … must match the name of your Worker" | The Worker name in the dashboard differs from `"name"` in `wrangler.jsonc`. Make them identical. |
| Build fails with a missing entry-point | Confirm `atlas-src/atlas-worker.js` is in the repository and that **Root directory** is `/`. |
| Site loads, Mentor says it can't connect | The secret is missing or was added under Build variables. Add it under Variables and Secrets (Step 4). |
| Mentor fails with a 502 in the logs | Invalid key, no API credits, or a wrong model name. |
| Opened `index.html` by double-clicking | The Mentor only works on the deployed site or `wrangler dev`, where `/api/chat` exists. |
| Pull-request preview has no Mentor | Previews have separate settings; add the secret under the Worker's Preview settings if you want it. |

## Privacy notes
- Progress, goals, name and the Mistake Journal (including screenshots) stay in the student's browser.
- Mentor messages, plus first name, goal, unit progress and mistake counts, are sent to Claude through your Worker to personalize answers.
- Many SAT students are minors. Consider adding a privacy notice, and review Anthropic's usage policies for applications serving minors before a public launch.

## Content notes
Lessons and practice questions are original, not official College Board material. Test dates follow College Board's published schedule (2027–28 dates are anticipated); confirm when registering. Video links open YouTube searches for each topic.
