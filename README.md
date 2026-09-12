# lukstei.com

Source code for [lukstei.com](https://lukstei.com), built with [Hugo](https://gohugo.io/) and the [hugo-coder](https://github.com/luizdepra/hugo-coder) theme.

## Requirements

- [Hugo Extended](https://gohugo.io/installation/) (`brew install hugo`)
- Git with submodules initialized

## Getting Started

### 1. Initialize Submodules

The site theme lives in a git submodule under `themes/hugo-coder`:

```bash
git submodule update --init --recursive
```

### 2. Local Development

Run the local development server with draft posts enabled:

```bash
hugo server -D
```

Open [http://localhost:1313](http://localhost:1313) in your browser.

### 3. Build

Generate the static production build into `public/`:

```bash
hugo --gc --minify
```

## Adding Content

Create a new blog post:

```bash
hugo new posts/your-post-slug/index.md
```

Place images and other static assets directly inside the post bundle directory (`content/posts/your-post-slug/`).

## Deployment

Pushes to `main` automatically trigger GitHub Actions ([`.github/workflows/hugo.yaml`](.github/workflows/hugo.yaml)), which builds and deploys the site to GitHub Pages.
