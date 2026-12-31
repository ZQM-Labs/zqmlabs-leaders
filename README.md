# zqmlabs-leaders — source for the ZQM Labs hosting and community-organizer site

## Purpose and scope

The static source for leaders.zqmlabs.com: a hosting/community-organizer information page and public Communities directory rendered from the communities API. This repository is a website source and deployment helper, not evidence that the API, published offers, or hosted-game services are currently available.

## Status

Active, public source. The site is informational; live service and deployment status must be verified independently.

Source for **leaders.zqmlabs.com**, the ZQM Labs hosting and community-organizer site. It explains community and office game-hosting options, provides a four-step hosting guide, and renders a Communities directory from the public communities API. This repository contains the site source and its direct-upload deployment script; verify API availability, published offers, and the target Cloudflare Pages project before treating the site as operational.

## Layout

- `site/index.html` — the whole site (one self-contained page).
- `deploy.py` — direct-upload deploy to the Cloudflare Pages project
  `leaders` (direct upload; not git-connected). Usage: `python3 deploy.py site main`.
  **Execution prerequisite:** this script imports Muse's credential helper from
  the fixed path `/opt/muse/skills/custom-connector-setup/bin` and requires the
  `custom.cloudflare` surrogate credential plus the Python `blake3` package.
  It is therefore a Muse-environment deployment helper, not a portable
  standalone uploader. A clean workstation without that helper cannot run it.


## Quickstart

Preview the static page locally without deploying it:

```bash
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000/`. This serves the checked-in page only; any API-backed Communities content still depends on the configured public API. There is no separate build step or local test suite in this repository.

## Validation

The repository contains `site/index.html` and `deploy.py`; no CI workflow or automated test suite is present in the checked-in tree. Review the static page locally and verify the public Communities API separately. A local preview does not prove the production Cloudflare Pages project, API availability, published offers, or live site behavior.

## Security

The direct-upload script is not a portable standalone uploader. It imports Muse's credential helper from `/opt/muse/skills/custom-connector-setup/bin` and requires the `custom.cloudflare` surrogate credential plus Python `blake3`. Keep that credential and helper outside the repository; never replace the prerequisite with hard-coded tokens. Review API responses and site content for private community/member data before publication. Confirm the target Pages project and intended source before running any deployment helper.

## Relationships

- **Public studio site:** [zqmlabs-site](https://github.com/ZQM-Labs/zqmlabs-site) is the canonical zqmlabs.com source; this repository serves a focused leaders/community page.
- **Game operations:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) documents host preparation and event-day procedures.
- **Game content/player:** [quest-packs](https://github.com/ZQM-Labs/quest-packs) and [quest-player](https://github.com/ZQM-Labs/quest-player) own content and browser playback; this site does not activate an event.

## Maintenance

Maintained independently by ZQM Labs. The page is a single static `site/index.html`; the deployment helper depends on the Muse environment and is not portable to a clean workstation. Recheck the target Cloudflare Pages project, API contract, and live content before any deployment or availability claim.

## History

Stood up 2026-10-23 as a focused-content host (it previously mirrored
the apex site). Repo created the same day at Alex's direction so the
source survives any single machine.

## License

MIT — see [LICENSE](LICENSE). Third-party content and API data retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
