# Little Meadow Farm: hosted page

`public/index.html` is the game page, with the cloud-save server address built in.
Cloudflare publishes this repository to https://meadow-farm.andrewm-coms.workers.dev/ every time `main` changes
(Workers Builds: no build command, deploy command `npx wrangler deploy`).

Do not edit `public/index.html` by hand: it is generated from the game's source (`dist/hosted/index.html`).
