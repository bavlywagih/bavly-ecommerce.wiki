# Getting Started

## Requirements

- Node.js 20 or newer is recommended.
- npm is used in the examples below.

## Installation

Clone the repository, then enter its directory:

```bash
git clone https://github.com/bavlywagih/bavly-ecommerce.git
cd bavly-ecommerce
```

Install the dependencies:

```bash
npm install
```

## Run locally

Start the development server:

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000). Changes to source files are reflected during development.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Next.js development server. |
| `npm run build` | Produces an optimized production build. |
| `npm run start` | Serves the production build after `npm run build`. |
| `npm run lint` | Runs ESLint checks. |

## Production check

Before deployment, run:

```bash
npm run lint
npm run build
npm run start
```

The application can be deployed to Vercel or any hosting provider that supports Next.js.
