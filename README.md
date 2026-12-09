# fuckyoustan.github.io

Personal portfolio & site of STAN, live at **<https://fuckyoustan.github.io>**.

The site is **built automatically** from the source repository
[fuckyoustan/Serenity-Astro-Portfolio](https://github.com/fuckyoustan/Serenity-Astro-Portfolio)
by the [deploy workflow](.github/workflows/deploy.yml). It runs:

- on every push to this repo,
- every night (scheduled sync), and
- on demand: **Actions → Deploy portfolio → Run workflow**.

To change the site, edit the **source repo** — do not edit the deployed files here.
The workflow checks out the source, builds it with
`SITE_URL=https://fuckyoustan.github.io`, and publishes it via GitHub Pages.
