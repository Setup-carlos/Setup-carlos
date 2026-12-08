# Artwork and attribution

Original geometric cyber-city SVG illustrations and abstract rabbit/fox emblems, not official movie artwork. Unofficial fan-themed project; no affiliation with Disney. The previous repository's two project images are kept intact and are not distributed in this package.

Earlier profile revisions referenced [Readme Typing SVG](https://github.com/DenverCoder1/readme-typing-svg) and [Skill Icons](https://github.com/tandpfun/skill-icons). The current profile loads its illustrations from the repository.

## Cinematic artwork

The WebP illustrations in `cinematic/` were generated for this profile with OpenAI ImageGen. They depict an original animal technology city. The panoramic banners and footer are 1,440 pixels wide, and the district and section illustrations are 881 pixels wide.

- `hero-architect.webp` brings the two engineers into the foreground as they review a city model. `hero.webp` is the original blue-hour view. `footer.webp` shows the same city at sunrise.
- The eight numbered images depict the eight architecture districts in README order.
- `panorama.webp`, `design-studio.webp`, `growth.webp`, and `workshop.webp` illustrate the architecture, design methods, growth roadmap, and technology arsenal.
- The reference topology is in the [architecture documentation](../../architecture/README.md). The [profile workflow](../../.github/workflows/profile-3d.yml) generates [`contribution-city.svg`](contribution-city.svg) from GitHub contribution data.

## Dynamic illustrations

- [`profile-typing.svg`](profile-typing.svg) uses a local SVG animation and respects the reduced-motion preference.
- [`technology-radar.svg`](technology-radar.svg) shows the [four decision rings](../../architecture/technology-radar.md). Plot a technology only once there is project evidence for its position.
- [`github-metrics.svg`](github-metrics.svg) starts with a status image. After review and publication to `main`, add a classic personal access token with no scopes as the repository Actions secret `METRICS_TOKEN` to enable the first Metrics render. The shared workflow runs daily at 00:17 UTC and can also be dispatched manually on `main`. [Metrics setup](https://github.com/lowlighter/metrics/blob/v3.34/.github/readme/partials/documentation/setup/action.md)
