# Larksfall

A free cozy pixel-art witch life game that runs in the browser.

## Before you upload: set your two web addresses

These files use two placeholder addresses. Replace them everywhere (in VS Code: Edit > Replace in Files):

| Placeholder | Replace with |
|---|---|
| `https://larksfall.vercel.app` | The game's real address on Vercel |
| `https://larksfall-wiki.vercel.app` | Your wiki's real address |

They appear in `index.html`, `robots.txt`, `sitemap.xml` and `llms.txt`.

## Upload to GitHub, then Vercel

1. Create a new GitHub repository (for example `larksfall`) and upload every file in this folder to the top level of the repository.
2. In Vercel, choose **Add New > Project**, pick the repository and press **Deploy**. No build settings are needed. Leave Framework Preset as "Other".
3. Optional: in Vercel, **Settings > Domains** lets you add your own domain. If you do, use that domain in step 1 of "Before you upload" instead.
4. After it is live, add the site to Google Search Console and Bing Webmaster Tools, and submit `https://YOUR-ADDRESS/sitemap.xml`.

## What is in this folder

| File | What it does |
|---|---|
| `index.html` | The game, with a title screen (Continue, New Game, Wiki, How to play) and search-friendly text and FAQ |
| `og-image.png` | The preview picture shown when the link is shared |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Browser tab and home-screen icons |
| `site.webmanifest` | Lets players add the game to their home screen like an app |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index |
| `llms.txt` | A plain summary of the game for AI assistants and answer engines |
| `vercel.json` | Vercel settings: caching and basic security headers |

## Handy links

- `https://YOUR-ADDRESS/?play` skips the title screen and opens the game straight away. Use this for "Play now" buttons on the wiki.

## Saves

Saves are stored in each player's browser. Saves from the Claude artifact version do not carry over automatically: players can move them with **Menu > Save Code** (copy in the old version, paste in the new one).
