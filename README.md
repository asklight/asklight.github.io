# asklight blog

Hexo source repository for `https://asklight.github.io`.

## Local Hexo commands

```bash
npm install
npm run build
npm run server
```

## GitHub Pages

This repository deploys with GitHub Actions from `.github/workflows/pages.yml`.
In GitHub, set `Settings` -> `Pages` -> `Build and deployment` -> `Source` to `GitHub Actions`.

## Qexo local admin

Start Qexo:

```bash
docker compose up -d
```

Open:

```text
http://localhost:8000
```

Initial Qexo settings:

- Blog type: Hexo
- Provider: GitHub
- Repository owner: `asklight`
- Repository name: `asklight.github.io`
- Branch: `main`
- Posts path: `source/_posts`
- Site URL: `https://asklight.github.io`

Use a GitHub token with repository `Contents: Read and write`.
If Qexo asks for workflow permissions, also grant `Workflows: Read and write`.
