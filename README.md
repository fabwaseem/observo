# Observo

A feedback board where product teams collect ideas from their users and users sign in with a crypto wallet. Create a board, pick a theme, let people post requests, upvote and comment, and move each post through its status.

This repository is the web app. The API it talks to is [observo-be](https://github.com/fabwaseem/observo-be).

## Features

- Wallet login with Reown AppKit and ethers: sign a message, no email or password
- Boards with a public page at `/b/<slug>` and eight themes: light, dark, retro, cyberpunk, cupcake, aqua, valentine and synthwave
- Posts with a title, description, status (new, work in progress, shipped, cancelled), upvotes and comments
- Owner dashboard to create and manage boards and their posts
- Browse and vote before signing in; the API links that activity to your wallet when you connect
- Landing page, privacy policy and terms pages

## Tech stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion, Reown AppKit, ethers v6.

## Quick start

```bash
git clone https://github.com/fabwaseem/observo.git
cd observo
npm install
cp .env.example .env.local    # fill in the values
npm run dev                   # http://localhost:3000
```

Run [observo-be](https://github.com/fabwaseem/observo-be) as well and point `NEXT_PUBLIC_API_URL` at it (for example `http://localhost:3300/api/v1`).

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Base URL of the Observo API |
| `NEXT_PUBLIC_APP_URL` | Public URL of this app |
| `NEXT_PUBLIC_REOWN_PROJECT_ID` | Project ID from the Reown (WalletConnect) dashboard |

## Deploy

Deploy on Vercel or any Node host. It needs the API running somewhere reachable and a Reown project ID.

## License

[MIT](LICENSE)

Built by [Waseem Anjum](https://fabwaseem.com).
