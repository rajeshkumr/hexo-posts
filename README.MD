# Hexo Blog

A fast and simple blog powered by [Hexo](https://hexo.io/).

---

# Requirements

Install one of the following:

- Node.js + npm
- OR Bun

Also install:

- Git

Check versions:

```bash
node -v
npm -v
bun -v
git --version
```

---

# Install Hexo CLI

## Using npm

```bash id="f1b2dw"
npm install -g hexo-cli
```

## Using Bun

```bash id="ez6k34"
bun add -g hexo-cli
```

---

# Install Project Dependencies

Inside the project directory:

## Using npm

```bash id="kjrf3w"
npm install
```

## Using Bun

```bash id="z8s4e7"
bun install
```

---

# Run the Blog Locally

## Using npm / Node.js

```bash id="fxdhyj"
hexo server
```

Or:

```bash id="5j1h2x"
npm run server
```

---

## Using Bun

```bash id="z40ztr"
bunx hexo server
```

Or:

```bash id="m4b2kh"
bun run server
```

---

Open in browser:

```text id="jlwm6z"
http://localhost:4000
```

---

# Create a New Post

Generate a new post:

```bash id="9weo6f"
hexo new "My First Post"
```

Example:

```bash id="x69f54"
hexo new "Nodejs Tips"
```

Generated files are stored in:

```text id="9fl6r3"
source/_posts/
```

---

# Post Format

Example post:

```markdown
---
title: My First Post
date: 2026-05-10
tags:
  - nodejs
  - javascript
categories:
  - Development
---

# Hello World

This is my first Hexo blog post.
```

---

# Generate Static Files

## Using npm / Node.js

```bash id="g3p9x1"
hexo generate
```

Or:

```bash id="xy94jw"
hexo g
```

---

## Using Bun

```bash id="b1odlf"
bunx hexo generate
```

---

Generated static files are stored in:

```text id="zjlwmx"
public/
```

---

# Clean Generated Files

## Using npm

```bash id="g7f2q1"
hexo clean
```

## Using Bun

```bash id="9kl1as"
bunx hexo clean
```

---

# Deploy Blog

## Using npm

```bash id="2h7a8v"
hexo deploy
```

Or:

```bash id="6qg7s2"
hexo d
```

---

## Using Bun

```bash id="okzyz4"
bunx hexo deploy
```

---

# Common Workflow

## Start development server

```bash id="y5h90x"
hexo clean
hexo generate
hexo server
```

---

## Create and publish a post

```bash id="sdq5qx"
hexo new "New Article"
hexo generate
hexo deploy
```

---

# Useful Commands

| Command | Description |
|---|---|
| `hexo new "title"` | Create new post |
| `hexo server` | Start local server |
| `hexo generate` | Generate static site |
| `hexo deploy` | Deploy blog |
| `hexo clean` | Clean generated files |

---

# Folder Structure

```text
source/_posts/   -> Blog posts
themes/          -> Themes
public/          -> Generated static files
_config.yml      -> Main configuration
```

---

# Install a Theme

Example:

```bash id="jq0sl5"
git clone <theme-repo-url> themes/theme-name
```

Update `_config.yml`:

```yml
theme: theme-name
```

---

# Troubleshooting

## Port already in use

Run on another port:

```bash id="kl8jvx"
hexo server -p 5000
```

---

## Clear cache and rebuild

```bash id="zz4fh1"
hexo clean
hexo generate
```

---

# References

- https://hexo.io/docs/
- https://hexo.io/themes/

---
