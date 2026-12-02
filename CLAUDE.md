# impkt-motion

`@atomic-ui/motion` compiles motion to the platform. Motion is authored as data on nodes, and `compileMotion` turns it, at build time or on the server, into a scoped stylesheet and a small `MotionPlan` that the browser runtime (`startMotion`) reads. Pages keep a zero-script fallback, and all timing comes from CSS custom properties so reduced motion is honoured. It is published to npm as a public package. The README is the full reference for the data model, presets, React hooks and the Vite plugin.

## Commands

This package uses npm, with `package-lock.json`.

| Task             | Command                                            |
| ---------------- | -------------------------------------------------- |
| Install          | `npm install`                                      |
| Build to `dist/` | `npm run build`                                    |
| Types            | `npm run typecheck`                                |
| Tests            | `npm test`, or `npm run test:watch`                |
| Formatting       | `npm run format:check`, or `npm run format` to fix |

## Checks before a pull request

The repository has no GitHub CI, so the relevant checks are local. Run `npm run format:check`, `npm run typecheck`, `npm test` and `npm run build` on the branch, and say in the pull request that they passed.

## Rules for this repository

- The motion data model in `src/schemas.ts` is the public contract. Change it in a backwards-compatible way, or raise the version as a breaking change.
- Every motion must have a zero-script fallback and must honour `prefers-reduced-motion` and the `.impakt-motion-reduced` class. Never add timing that bypasses the CSS custom properties.
- The compiler is pure: `compileMotion` takes data and returns CSS and a plan, with no DOM access. Keep browser code in `src/runtime.ts`, React code in `src/react.tsx` and build tooling in `src/vite.ts`.
- `zod` is the only runtime dependency. Ask me before adding another.
- Motion tokens follow the Impakt design system. Products and sites use this with `impkt-design-system`, never with Strata.
- Publishing to npm needs the `atomic-ui` npm account. Raise the version in `package.json`, and ask me before publishing.

## Layout

- `src/compile.ts` and `src/choreography.ts` compile nodes into CSS and the plan, and `src/presets.ts` holds the named presets.
- `src/runtime.ts` is the browser runtime, `src/tokens.ts` injects the motion tokens, `src/react.tsx` holds the React bindings and hooks, and `src/vite.ts` is the Vite plugin.
- `src/compile.test.ts` holds the tests.
