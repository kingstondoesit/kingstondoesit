<picture>
    <img src="https://kingstondoesit.github.io/kingstondoesit/neofetch.svg" alt="Kingstondoesit's GitHub profile stats" />
</picture>

<!---
## Generate the profile SVG

This repository includes the same SVG profile generator and scheduled GitHub Pages deployment as the parent project. The generator gets the GitHub identity from `GH_API_TOKEN`, so use a token belonging to `kingstondoesit`.

### Run locally

Use Node.js 20 or newer. In PowerShell, from this directory:

```powershell
Copy-Item .env.example .env
npm install
npm run build
```

Fill in the values in `.env` first. The generated file will be `output/neofetch.svg`. Do not commit `.env`.

### Configure GitHub Actions

Add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Where to get it |
| --- | --- |
| `API_LEAGUE_KEY` | Create an account at [API League](https://apileague.com/) and copy an API key from its dashboard. The generator uses its image-to-ASCII endpoint. |
| `GH_API_TOKEN` | For `kingstondoesit`, create a classic token at GitHub **Settings → Developer settings → Personal access tokens → Tokens (classic)**. Grant `read:user`; add `repo` if you want private-repository totals or private contribution data. |
| `WAKATIME_API_KEY` | Use the OAuth token shown at [WakaTime OAuth](https://wakatime.com/oauth), not the API key in account settings. That token already grants access to total coding time, editors, and languages; no extra scopes need configuring. |

Set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow refreshes and deploys the SVG every 12 hours and can also be started manually from the Actions tab.

The workflow is at this repository's root under `.github/workflows`. It runs on a 12-hour schedule or when started manually from the Actions tab; it does not currently run on pushes. It is independent of the parent `Judge-Paul` repository's workflow.

`STREAK_SVG_PATH` is set by the workflow and does not need to be a secret. For a local build it is optional; without it, the generator fetches streak data directly. The OS, frameworks, role, and status shown in the SVG are static profile text in `generate-svg.js` and can be edited there.

<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://www.javascript.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/> </a> 
<a href="https://www.w3schools.com/css/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="css3" width="40" height="40"/> </a> 
<a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/> </a>
<a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="40" height="40"/> </a>


<p><img align="left" src="https://github-readme-stats.vercel.app/api?username=kingstondoesit&show_icons=true&theme=react" alt="kingstondoesit" /></p>
---> 

<!---
<p><img align="center" src="https://github-readme-stats.vercel.app/api/top-langs?username=kingstondoesit&show_icons=true&locale=en&layout=compact" alt="kingstondoesit" /></p>
---> 

<!---
kingstondoesit/kingstondoesit is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
