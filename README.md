# Thus Said Zarathustra — Official Website

A static, English-language artist website for **Thus Said Zarathustra**.

## Content
- Music streamed through an embedded SoundCloud player.
- A dedicated archive area for the project's original artwork.
- An editorial area for short stories connected to compositions.
- An overview of the project's darkwave, post-punk, ritual and cinematic aesthetics.

Unpublished stories and cover art are deliberately **not fabricated**; placeholders will be replaced with approved source materials.

## Deploy to Cloudflare Pages
1. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Select `leonidesgolivo1983/-Thus-Said-Zarathustra-`.
3. Production branch: `main`; framework preset: `None`.
4. Build command: **leave empty**. Build output directory: `/` (repository root; choose `.` if the interface expects a relative path).
5. Deploy. Cloudflare will provide a `.pages.dev` URL and deploy new commits automatically.

This is a plain static HTML, CSS, JavaScript site; no package manager, build tools, paid services or secrets are required.

## Before promoting publicly
- **Verify the embedded SoundCloud profile URL** in `index.html`; the user-provided short share URL is the reliable direct profile link, while the assumed canonical path is not yet independently confirmed.
- Add approved cover artwork to the artwork section.
- Add the original short story and its corresponding SoundCloud track.

© Thus Said Zarathustra. All rights reserved.
