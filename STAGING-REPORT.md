# Staging report

Private staging for the Short-video craft pack. Four rewritten skills, four original examples, four sanitized provenance sidecars and five editing and review runbooks. The written examples cover a storyboard, a narrated manifest, a fictional performance baseline and a copy audit.

## Files

- `LICENSE`
- `README.md`
- `STAGING-REPORT.md`
- `runbooks/copy-clarity-audit.md`
- `runbooks/diagnose-first-retention-drop.md`
- `runbooks/dialogue-sound-and-reaction-edit.md`
- `runbooks/shorts-experiment.md`
- `runbooks/storyboard-to-reel.md`
- `skills/copy-clarity-audit/EXAMPLE.md`
- `skills/copy-clarity-audit/SKILL.md`
- `skills/copy-clarity-audit/copy-clarity-audit.skillprov.json`
- `skills/narrated-reel-scene-manifest/SKILL.md`
- `skills/narrated-reel-scene-manifest/example-barrel.json`
- `skills/narrated-reel-scene-manifest/narrated-reel-scene-manifest.skillprov.json`
- `skills/short-video-outlier-research/SKILL.md`
- `skills/short-video-outlier-research/example-outliers.csv`
- `skills/short-video-outlier-research/short-video-outlier-research.skillprov.json`
- `skills/storyboard-before-render/EXAMPLE.md`
- `skills/storyboard-before-render/SKILL.md`
- `skills/storyboard-before-render/storyboard-before-render.skillprov.json`

## Licence and upstream verification

The [MIT licence](LICENSE) covers the original prose and fixtures. I chose it because the brief calls for a permissive licence that allows adaptation and commercial reuse with the copyright and licence notices retained. The pack consists of original writing and fictional data. Creator links attribute ideas and carry their own terms. [MIT licence text at the Open Source Initiative](https://opensource.org/license/mit).

| Tool or service | Upstream and licence | Role |
| --- | --- | --- |
| Gitleaks 8.30.1 | MIT. [Release](https://github.com/gitleaks/gitleaks/releases/tag/v8.30.1) and [tagged licence](https://github.com/gitleaks/gitleaks/blob/v8.30.1/LICENSE) | Local secret scanner. The downloaded archive matched the SHA-256 in the official release asset metadata. |
| Git for Windows 2.55.0.windows.5 | GPL-2.0-only for Git itself, with component-specific exceptions documented upstream. [Upstream](https://gitforwindows.org/) and [tagged COPYING](https://github.com/git-for-windows/git/blob/v2.55.0.windows.5/COPYING) | Local history and staging checks. |
| Python 3.12.10 | PSF License Version 2 and notices for included components. [Upstream and licence](https://docs.python.org/3.12/license.html) | Local fixture and content checks. |
| PyYAML 6.0.3 | MIT. [Upstream](https://github.com/yaml/pyyaml) and [tagged licence](https://github.com/yaml/pyyaml/blob/6.0.3/LICENSE) | Local skill frontmatter parsing. |
| vidIQ | Proprietary service. [Upstream](https://vidiq.com/) and [service terms](https://vidiq.com/terms/) | Creator credit and source link only. |
| Facebook | Hosted service. [Facebook](https://www.facebook.com/) and [Meta's filed copy of the service terms](https://oag.ca.gov/sites/default/files/Meta%20California%20AB%20587%20Terms%20of%20Service%20Report%20-%20H1%202026.pdf/Meta%20California%20AB%20587%20Terms%20of%20Service%20Report%20-%20H1%202026.pdf#page=11) | Hosts the credited reels. |
| YouTube | Hosted service. [YouTube](https://www.youtube.com/) and [service terms](https://www.youtube.com/t/terms) | Hosts the credited Harry Dry interview. |

The tools used for local verification are external to the pack. The workflows have zero runtime dependencies and bundle zero third-party code or media.

## Verification and scan evidence

The initial scans below covered the 19 pack files before this report was written. Scanner output is shown with timestamps omitted.

| Command | Observed output |
| --- | --- |
| `gitleaks dir . --redact --no-banner --no-color` | `no leaks found` (exit 0) |
| `gitleaks git . --staged --redact --no-banner --no-color --log-level warn` | No output (exit 0) |
| `git diff --cached --check` | No output (exit 0) |
| `python quick_validate.py <skill-directory>` using the local validator once per skill | `Skill is valid!` for all four (exit 0) |
| `python -` with a local audit supplied via standard input | `Privacy and text-only scan: 19 files, 0 findings`, `Relative links: 16 passed`, and `Provenance: 4 sidecars parsed and matched to README credits` (exit 0) |
| Same fixture audit | `Manifest: 3 scenes, 13500 ms continuous; injected 250 ms gap rejected` and `Outlier fixture: 5 peers, median 560, ratio 3.00; small and zero baselines rejected` (exit 0) |

The privacy audit checked filenames and text for filesystem paths, account and credential markers, project and workstation identifiers, and mentions of excluded software. I reviewed the provenance against the pinned source snapshot and reconciled the creator credits against the editing notes. The storyboard and copy examples were reviewed as written exercises. The scene fixture validates the manifest structure and timing. The comparison fixture uses invented view counts.

## Creator credits

The [README credit list](README.md#creator-credits) links each source.

- Storyboard and animation planning. Prompteafacil, Sabrina Ramonov and Marktalksai.
- Narrated scenes. Trywithmark and Deft Skills.
- Outlier research. Faceless Launchpad.
- Copy and retention review. Jonathan Lutz Consulting, Harry Dry and Viewcci Short-Form Tips.
- Dialogue and reaction editing. Howmidforn.
- Experiment design and retention diagnosis. vidIQ and Kien Nguyen (Kienobi).

## Open questions before any release

- Dylan's approval of public release and the draft MIT notice is pending.
- The reel credits use the links recorded in provenance. Anonymous playback of the credited reels remains unverified.
