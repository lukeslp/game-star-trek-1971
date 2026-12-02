# Star Trek 1971 - Interface Variants

I use these standalone HTML pages to explore different interfaces for Star Trek 1971. They are demos with placeholder commands and demo data, separate from the playable React game.

## Running the demos

From the repository root, follow the [development setup](../../../README.md#running-it), run `pnpm dev`, and open `http://localhost:3000/variants/`. Use the port Vite prints if 3000 is busy.

After `pnpm build` and `pnpm start`, the same URL serves the production files. With a custom base path, append `variants/` to that path, for example `/games/star-trek/variants/`.

## Interfaces

| Directory | Interface | Design elements |
|-----------|-----------|-----------------|
| `brutalist/` | Brutalist Terminal | Black, white, and red; monospace text; ASCII sector display |
| `neumorphic/` | Neumorphic Space Command | Soft shadows, rounded panels, Space Grotesk font |
| `glass/` | Glassomorphism HUD | Translucent panels, backdrop blur, Orbitron font |
| `mobile/` | Mobile Card Interface | Bottom navigation, modal sheets, touch controls, Inter font |
| `cyberpunk/` | Cyberpunk Neon Terminal | Neon colors, CRT effects, Share Tech Mono and Rajdhani fonts |
| `tng/` | The Next Generation LCARS | LCARS-style panels, sensor grid, Antonio font |

Each directory contains an `index.html` with inline styles and JavaScript. The selector is `index.html` in this directory.

## Current limits

These pages do not use the React game's `GameEngine` or `CommandProcessor`. Commands often display placeholder responses rather than changing a mission state. The Brutalist and TNG pages reference `shared/game-core.js`, which is absent from this repository. They need further integration before they can provide full gameplay.

Fonts load from Google Fonts, and the pages include external analytics. Blur and animation effects can affect performance. Keyboard, touch, and accessibility behavior need browser testing; the presence of a particular visual style does not establish accessibility support.

## Credits

Original game: Mike Mayfield (1971). Super Star Trek: Bob Leedom (1974).

Design influences include Unix terminals, DOS, brutalist web design, Apple interface styles, Material Design, Blade Runner, Cyberpunk 2077, and arcade terminals.

## License

The implementation is licensed under [MIT](../../../LICENSE). See [CREDITS.md](../../../CREDITS.md) for third-party material and trademark limits.
