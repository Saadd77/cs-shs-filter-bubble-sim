# Filter bubble simulator

A small web simulation that shows how the people who control a social media algorithm can shape what users see, and who they become.

Made for SHS Week at CentraleSupélec (November 2025). It is satire, and it collects no real data.

## How it works

1. **Platform owner's panel** (`/admin`): change what the algorithm promotes, such as political content, outrage, influencers, screen time or censorship.
2. **User feed** (`/user`): the same feed as a user sees it, rebuilt from those choices.
3. **Daily report** (`/report`): how the simulated user has changed on five scales: polarisation, nationalism, consumerism, anxiety and screen-time addiction.

The effects are simple rules written for the demonstration (`src/utils/`). They are not based on real user data and predict nothing.

## Run it

Needs Node.js 18 or later.

```bash
npm install
npm run dev
```

## Built with

React, TypeScript, Vite and Tailwind CSS. The project started from a Bolt template.
