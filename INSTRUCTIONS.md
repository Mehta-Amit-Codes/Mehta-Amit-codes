# Setup & Maintenance

Notes for maintaining this profile README (`Mehta-Amit-Codes/Mehta-Amit-Codes`).

## First-time setup

1. Create a **public** repository named exactly `Mehta-Amit-Codes` (the name must match the username for the README to appear on the profile).
2. Push these files to the `main` branch.
3. Go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions** and save. The snake workflow needs this to publish to the `output` branch.
4. Go to **Actions → Generate Snake → Run workflow** to generate the first animation. After that it refreshes every 12 hours.

## What to edit

| What | Where |
| :-- | :-- |
| Banner image | `assets/banner.png` (1584 × 396 px) |
| Typing banner lines | the `lines=` parameter of the typing SVG URL at the top of `README.md` (separate lines with `;`, spaces as `+`) |
| About section | the **About** section of `README.md` |
| Social links | the badge row under the typing banner |
| Tech stack | the **Tech Stack** section; icon ids come from the [Skill Icons](https://github.com/tandpfun/skill-icons) list |
| Featured projects | the **Featured Projects** tables |
| Snake workflow | `.github/workflows/snake.yml` |

## Troubleshooting

- **Snake image is broken:** run the *Generate Snake* workflow once and confirm the `output` branch exists.
- **A stats card shows an error:** these are free third-party services that occasionally hit rate limits. Wait and reload, or remove the card.
- **A project link returns 404:** check that the repository name and capitalisation match exactly.

## Credits

This profile README is built with the following open-source projects:

- [readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg): typing banner
- [Shields.io](https://shields.io): badges
- [Skill Icons](https://github.com/tandpfun/skill-icons): tech icons
- [snk](https://github.com/Platane/snk): contribution snake
- [github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats): streak stats
- [github-profile-summary-cards](https://github.com/vn7n24fzkq/github-profile-summary-cards): stats cards

The original profile template is MIT licensed; see [LICENSE](LICENSE).
