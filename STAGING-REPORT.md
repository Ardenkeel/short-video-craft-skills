# Staging report

The [README](README.md) links the skills, worked example, credits, picture checklist and discovery targets. The separate full-edition draft adds editable worksheets and an extended example.

## Included files

- AWESOME-TARGETS.md
- EXAMPLE.md
- LICENSE
- README.md
- STAGING-REPORT.md
- pictures/README.md
- runbooks/copy-clarity-audit.md
- runbooks/diagnose-first-retention-drop.md
- runbooks/dialogue-sound-and-reaction-edit.md
- runbooks/shorts-experiment.md
- runbooks/storyboard-to-reel.md
- skills/better-reels/SKILL.md
- skills/captions-and-covers/SKILL.md
- skills/copy-clarity-audit/EXAMPLE.md
- skills/copy-clarity-audit/SKILL.md
- skills/copy-clarity-audit/copy-clarity-audit.skillprov.json
- skills/narrated-reel-scene-manifest/SKILL.md
- skills/narrated-reel-scene-manifest/example-barrel.json
- skills/narrated-reel-scene-manifest/narrated-reel-scene-manifest.skillprov.json
- skills/short-video-outlier-research/SKILL.md
- skills/short-video-outlier-research/example-outliers.csv
- skills/short-video-outlier-research/short-video-outlier-research.skillprov.json
- skills/storyboard-before-render/EXAMPLE.md
- skills/storyboard-before-render/SKILL.md
- skills/storyboard-before-render/storyboard-before-render.skillprov.json
- skills/video-postmortem/SKILL.md

## Upstream and licences

MIT applies to original text and fixtures. The workflows have zero mandatory software dependencies and bundle zero third-party software or media.

| Tool or platform | Licence or terms | Use |
| --- | --- | --- |
| GitHub | [Hosted service terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) | Free core |
| Gumroad | [Hosted service terms](https://gumroad.com/terms) | Full edition |
| Facebook | [Hosted service terms](https://www.facebook.com/terms.php) | Creator links |
| Gitleaks | MIT. [Tagged licence](https://github.com/gitleaks/gitleaks/blob/v8.30.1/LICENSE) | Local scanner, archive verified against upstream SHA-256 manifest |
| Git | GPL-2.0-only. [Upstream licence](https://github.com/git/git/blob/master/COPYING) | Local version control |
| Python | PSF License Version 2 with component notices. [Upstream licence](https://docs.python.org/3.12/license.html) | Local content audit and packaging |
| Skills CLI | MIT. [Upstream licence](https://github.com/vercel-labs/skills/blob/main/LICENSE) | External discovery route |
| YouTube and Studio | [Hosted service terms](https://www.youtube.com/t/terms) | Public creator links and metrics reference |
| vidIQ | [Hosted service terms](https://vidiq.com/terms/) | Existing creator credit |

## Verification

The local content check covers skill names and descriptions, relative links, text encoding, JSON syntax where present, and private paths, seat or machine identifiers and credential patterns. Gitleaks 8.30.1 checks the working tree, staged changes and committed history with redaction. Git checks staged whitespace. The buyer draft is secret-scanned and its core contents are compared byte-for-byte with the staged edition.

## Release gates

- Obtain individual approval from Dylan before public release or pricing.
- Clear and capture the real pictures listed in the [picture checklist](pictures/README.md) and reuse the same files across editions.
- Creator links come from source records. Anonymous playback of every credited social reel remains unverified.
