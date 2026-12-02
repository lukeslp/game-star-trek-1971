# Star Trek 1971

I rebuilt the 1971 Star Trek text game in React, with a retro terminal interface and an interactive tour.

[Play online](https://dr.eamer.dev/games/star-trek/)

## What is this?

Mike Mayfield wrote the original Star Trek game in 1971. You command the Enterprise, hunt Klingons across an 8x8 galaxy, dock at starbases when you're falling apart, and try to finish before the clock runs out.

This version keeps the galaxy layout, energy management, and torpedo physics, but swaps the teletype interface for a React UI with a retro terminal look. There's also an interactive tour if you've never played the original.

## Running it

Use Node.js `^20.19.0 || >=22.12.0`, as required by the locked Vite version, and the pnpm version pinned in `package.json`.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000/`. If that port is busy, Vite selects another port and prints its URL.

For production:

```bash
pnpm build
pnpm start
```

The production server also defaults to `http://localhost:3000/`; set `PORT` to use another port. To deploy under a subdirectory, use matching build and server paths:

```bash
VITE_BASE_PATH=/games/star-trek/ pnpm build
BASE_PATH=/games/star-trek pnpm start
```

Open `http://localhost:3000/games/star-trek/` for that configuration. Keep the trailing slash on `VITE_BASE_PATH` and omit it from `BASE_PATH`. Changing the build path requires rebuilding the client. The router uses Vite's build path automatically.

Run `pnpm check` for TypeScript checking. There is no test script configured.

## Current limits

The pages under `/variants/` are separate interface experiments, not alternate skins for the React game. Some are incomplete; see [the variants README](client/public/variants/README.md). Fonts and analytics load from external services. I exclude historical illustrations and third-party screenshots with unverified reuse permissions; see [CREDITS.md](CREDITS.md).

## How it plays

You get a mission briefing with a Klingon count and a stardate deadline. Navigate quadrants, scan for enemies, and blow them up before time expires. Dock at starbases to recharge and repair.

### Commands

| Command | What it does |
|---------|--------------|
| NAV | Warp to another quadrant |
| SRS | Short-range scan (your current sector) |
| LRS | Long-range scan (neighboring quadrants) |
| PHA | Fire phasers, always hits, weaker at distance |
| TOR | Fire photon torpedo, limited ammo, aimed by course heading |
| SHE | Redistribute energy to shields |
| DAM | Damage report |
| COM | Ship computer |

### Combat

Phasers are reliable but lose punch over distance. Torpedoes hit hard but you've got a limited supply and need to aim them. Shields soak damage but cost energy. Klingons shoot back every turn, so standing still in a hostile quadrant is a bad plan.

### Energy

Everything costs energy: warping, shooting phasers, running shields. Starbases are the only way to recharge. If you burn through your reserves in deep space, you're done.

### The galaxy

64 quadrants in an 8x8 grid. Each quadrant has 64 sectors. Stars block movement. Starbases are safe harbors. Klingons are everywhere else.

### Win/lose

Destroy every Klingon before the stardate deadline. If the Enterprise blows up or time runs out, game over.

## Practical advice

- Kill Klingons first, explore later
- Shields up before entering hostile quadrants
- Save torpedoes for when they matter
- Keep an eye on energy; running dry is how most games end
- Starbases fix everything, use them

## Stack

React 18, TypeScript, Vite, Tailwind CSS 4, Express (production server), wouter (routing).

## Credits

Original game: Mike Mayfield (1971)

## License

The implementation is licensed under [MIT](LICENSE). Historical game material and Star Trek trademarks are separate from that license; see [CREDITS.md](CREDITS.md).
