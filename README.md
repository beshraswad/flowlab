# FlowLab

An interactive two-point Bernoulli equation simulator built with Next.js, React, and TypeScript.

## Run locally

```powershell
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

## Deploy from GitHub

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository.
3. Import the repository into Vercel.
4. Keep the detected framework as Next.js.
5. Use `pnpm build` as the build command if Vercel does not detect it automatically.
6. Deploy. This version requires no environment variables.

The app can also be deployed to Railway or any Node.js host using:

```powershell
pnpm install
pnpm build
pnpm start
```

## Included

- Live Bernoulli and continuity calculations
- Animated SVG pipe with diameter and elevation changes
- Pressure, velocity, and energy-grade visualization
- Three learning presets
- Validation and cavitation warning
- Browser save and PDF export
- Physics tests with Vitest

## Scope

The current MVP assumes steady, incompressible, one-dimensional flow. Friction and minor losses are represented by a user-entered total head loss. Results are educational and should be independently verified for engineering design.
