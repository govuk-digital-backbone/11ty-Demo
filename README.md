# 11ty Demo

An example static site built with [Eleventy](https://www.11ty.dev/) and the [GOV.UK Eleventy Plugin](https://x-govuk.github.io/govuk-eleventy-plugin/).

This repository demonstrates how to set up an 11ty site with the UK Government Design System styling and deploy it to GitHub Pages.

## Live Site

View the deployed site: https://govuk-digital-backbone.github.io/11ty-Demo/

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm

### Installation

```bash
npm install
```

### Development

Run the development server with live reload:

```bash
npm run dev
```

The site will be available at `http://localhost:8080`.

### Build

Generate the static site:

```bash
npm run build
```

Output is written to the `_site` directory.

## Project Structure

```
.
├── docs/                 # Source content (markdown files)
├── _site/                # Generated output (gitignored)
├── eleventy.config.js    # Eleventy configuration
├── package.json          # Dependencies and scripts
└── .github/workflows/    # GitHub Actions for deployment
```

## Deployment

This site automatically deploys to GitHub Pages when changes are pushed to the `main` branch. The deployment is handled by a GitHub Actions workflow.

## Documentation

- [Eleventy Documentation](https://www.11ty.dev/docs/)
- [GOV.UK Eleventy Plugin](https://x-govuk.github.io/govuk-eleventy-plugin/)
- [GOV.UK Design System](https://design-system.service.gov.uk/)

## License

MIT
