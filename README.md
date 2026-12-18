# mrtopr.github.io

> GitHub profile showcase for user mrtopr: profile README, generated 3D city SVG and a scheduled workflow.

GitHub profile repository for `mrtopr`. The actual checkout lives in the nested `mrtopr/` folder: `mrtopr/README.md` is the profile README (animated header, about me, profile views counter, tech stack and stats), `mrtopr/profile-3d-city.svg` is a generated isometric 3D city illustration, and `mrtopr/.github/workflows/city.yml` regenerates it. The outer `README.md` is a tiny index note pointing at the nested repo.

## Features

- Rich GitHub profile README with animated header/description banner and profile views counter
- Generated 3D city SVG illustration (`profile-3d-city.svg`, ~165 KB)
- GitHub Actions workflow (`.github/workflows/city.yml`) to rebuild the city SVG on a schedule
- Nested git repository (`mrtopr/.git`) tracking the upstream profile repo

## Tech Stack

- Markdown
- SVG
- GitHub Actions
- GitHub Profile README widgets (external image services)

## Project Structure

```text
mrtopr/
  .github/
  README.md
  profile-3d-city.svg
README.md
README.old.md
```

## Getting Started

### Prerequisites

- A web browser to view the profile on GitHub
- GitHub Actions for regeneration

### Installation

```bash
# No dependencies to install (docs/profile content only)
```

### Run

```bash
# View at https://github.com/mrtopr
# Edit mrtopr/README.md and commit inside mrtopr/ to publish
```

## Usage

- Edit `mrtopr/README.md` for profile content; the workflow in `mrtopr/.github/workflows/city.yml` handles scheduled regeneration of the city SVG.

## Notes

- Structure wrinkle: the project root holds an outer `README.md` and the nested `mrtopr/` checkout (with its own `.git`), rather than the repo files sitting directly at the root.
- Generated SVG is committed to the repo; profile widgets are served by third-party services.
- Original outer README (18 bytes) is preserved as `README.old.md`.

## Links

- **Repository:** [https://github.com/mrtopr/mrtopr.github.io](https://github.com/mrtopr/mrtopr.github.io.git)
- **Category:** Portfolios
- GitHub profile: https://github.com/mrtopr
