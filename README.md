# BreakingBadQuoteGenerator

A single-page app that shows random Breaking Bad quotes.

## Overview

BreakingBadQuoteGenerator fetches a random quote from a public Breaking Bad quotes API and shows it with the character who said it. Pressing the button loads a new quote without reloading the page.

## Features

- Fetches a random quote on each request
- Shows the quote text with its character attribution
- Generates a new quote without a page reload
- `useQuote` hook that holds all fetching and state logic
- `quoteService` layer that keeps API calls out of the UI components
- Typed with TypeScript for props, responses and state

## Tech Stack

- **Language:** TypeScript
- **Framework:** React
- **Tools:** Vite, Jest and Testing Library, Vercel Analytics, Wrangler (Cloudflare)

## Architecture

A React single-page app. UI components consume the `useQuote` hook, which calls the `quoteService` module to reach the quotes API. `src/App.tsx` composes the page.

## Getting Started

### Prerequisites

- Node.js and npm

### Installation

```sh
git clone https://github.com/aprameyak/BreakingBadQuoteGenerator.git
cd BreakingBadQuoteGenerator
npm install
```

### Usage

```sh
npm start
```

Other scripts: `npm run build`, `npm test`, `npm run type-check`, `npm run preview`.

Live site: https://breakingbadquotes.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
