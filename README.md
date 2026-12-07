<div align="center">

# Sous Chef

**A weekly meal planner that turns the recipes you pick into one shopping list.**

[![Deploy](https://github.com/Xeoul/sous-chef/actions/workflows/pages.yml/badge.svg)](https://github.com/Xeoul/sous-chef/actions/workflows/pages.yml)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Single file](https://img.shields.io/badge/build_step-none-2ea44f)
![Dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)

[**Live demo**](https://xeoul.github.io/sous-chef/) · [Case study](https://xeoul.github.io/projects/sous-chef/)

<img src="https://xeoul.github.io/images/projects/sous-chef.webp" alt="Sous Chef weekly plan and shopping list" width="760">

</div>

## Features

- **Plan the week.** Tap recipes to plan them and set how many servings of each you're cooking.
- **One shopping list.** Ingredients are scaled to your servings and merged across recipes. View them combined or
  grouped by recipe, check them off as you shop, and switch between US and metric units.
- **Cook view.** Each planned recipe's scaled ingredients and step-by-step directions.
- **AI recipe import** (when run inside Claude). Search the web, paste a link, or paste an ingredient list, and the
  recipe is sorted into fields for you.

## How it runs

It's a single self-contained page (`index.html`): plain HTML, CSS and JavaScript with no build step and no
dependencies.

| Where | Storage | Recipe import |
|---|---|---|
| **Inside Claude** | Recipes and the week's plan sync through Claude's artifact database | AI parsing and web search |
| **Anywhere else** (including the demo) | Your browser's localStorage | Type a recipe in |

`demo-seed.js` fills in a few sample recipes the first time the demo opens with nothing saved, so there's something to
try. It never touches recipes you've added.

## Run it locally

Serve the folder with any static file server, for example:

```sh
python3 -m http.server 8080   # http://localhost:8080
```

## Deploy

[`pages.yml`](.github/workflows/pages.yml) publishes the page to the `gh-pages` branch on every push to `main`.

One-time setup, if the demo doesn't appear after the first run: **Settings → Pages → Build and deployment → Source:
Deploy from a branch → `gh-pages` / `(root)`**.
