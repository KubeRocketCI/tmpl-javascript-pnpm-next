# tmpl-javascript-pnpm-next

KubeRocketCI template for a web app built with Next.js 16 (App Router), React 19 and TypeScript, packaged as a standalone Node.js server.

## Stack

| Component       | Version                                         |
| --------------- | ----------------------------------------------- |
| Node.js         | 24 LTS to build, `node:26.2.0-alpine3.23` image |
| Next.js         | 16 (`output: 'standalone'`)                     |
| React           | 19                                              |
| TypeScript      | 6                                               |
| Styling         | Tailwind CSS 4                                  |
| Package manager | pnpm 11                                         |
| Tests           | Vitest, Testing Library, V8 coverage            |
| Lint            | ESLint 9 with `eslint-config-next`, Prettier    |

ESLint stays on 9 because `eslint-plugin-react` inside `eslint-config-next` does not run on ESLint 10 yet.

## Scripts

```bash
pnpm install --frozen-lockfile                  # install dependencies
pnpm run dev             # dev server on http://localhost:3000
pnpm run build           # production build to .next/
pnpm run type-check      # tsc
pnpm run lint            # ESLint
pnpm run format:check    # Prettier
pnpm test                # run the tests
pnpm run test:coverage   # tests with coverage
```

## Docker

The Dockerfile copies `.next/standalone`, `.next/static` and `public/`, so build first. The server listens on port 8080.

```bash
pnpm install --frozen-lockfile && pnpm run build
docker build -t tmpl-javascript-pnpm-next .
docker run --rm -p 8080:8080 tmpl-javascript-pnpm-next
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
