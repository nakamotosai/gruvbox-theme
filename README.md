# gruvbox-theme

**Gruvbox color tokens + Claude/agent skill** so you (or an AI agent) can retheme a web panel without hunting hex codes.

Default: **classic dark medium** — warm charcoal `#282828`, cream text `#ebdbb2`, orange accent `#fe8019`.

### All sub-themes at a glance

![All gruvbox-theme variants](docs/compare.svg)

Open the interactive wall: [preview/index.html](preview/index.html) · compact strip: [docs/swatch-hint.svg](docs/swatch-hint.svg)

Regenerate previews after token edits:

```bash
python scripts/build_tokens.py
python scripts/build_preview_svg.py
python scripts/assert_tokens.py
```

## Why this exists

Gruvbox is everywhere in terminals and editors, but product UIs still re-type the same hexes (or invent cool-gray fakes). This repo packages:

1. Official absolute palette (morhetz)
2. Semantic tokens agents actually write (`--bg`, `--ink`, `--accent`)
3. Sub-themes: dark/light × hard/medium/soft, plus Material and Baby
4. A `SKILL.md` with step-by-step **apply** instructions for Claude Code / similar agents

Not a full design system (no component library, no brand voice). Just the palette contract.

## Quick start (human)

```html
<link rel="stylesheet" href="css/default.css" />
<body class="gruvbox-apply">
  <!-- uses classic-dark-medium on :root -->
</body>
```

Multi-variant:

```html
<link rel="stylesheet" href="css/all.css" />
<html data-theme="classic-dark-hard" class="gruvbox-apply">
```

## Quick start (Claude Code agent)

```bash
git clone https://github.com/nakamotosai/gruvbox-theme.git ~/.claude/skills/gruvbox-theme
```

Then ask: *“用 gruvbox 主题改这个面板”* / *“Apply gruvbox-theme classic-dark-medium to this app”*.

The skill tells the agent to read `tokens/semantic/<id>.json` and wire CSS variables — not invent colors.

## Sub-themes

| id | notes |
|----|--------|
| `classic-dark-medium` | **Default** · official medium |
| `classic-dark-hard` | bg0 `#1d2021` |
| `classic-dark-soft` | bg0 `#32302f` |
| `classic-light-*` | cream paper + faded accents |
| `material-dark-*` | sainnhe Material accents (softer) |
| `baby-dark-medium` | gruvbox-baby chrome |

Contrast only changes background depth; classic dark accents stay bright orange/aqua/etc.

## Layout

```
SKILL.md                      # agent entry
tokens/
  absolute.json               # full official hex table
  index.json                  # catalog
  semantic/*.json             # one file per sub-theme
css/
  default.css                 # fastest drop-in
  all.css                     # everything
  absolute.css | themes.css | apply.css
docs/
  compare.svg                 # README multi-theme wall (all 10)
  swatch-hint.svg             # compact family strip
preview/index.html            # interactive compare wall
scripts/build_tokens.py       # regenerate tokens + CSS
scripts/build_preview_svg.py  # regenerate compare art
scripts/assert_tokens.py      # CI-ish check
references/                   # research notes
```

## Verify

```bash
python scripts/build_tokens.py
python scripts/build_preview_svg.py
python scripts/assert_tokens.py
```

Open `preview/index.html` in a browser, or view `docs/compare.svg` in the README.

## Credits

- [morhetz/gruvbox](https://github.com/morhetz/gruvbox) — classic palette (MIT/X11)
- [sainnhe/gruvbox-material](https://github.com/sainnhe/gruvbox-material) — material accents (MIT)
- [luisiacc/gruvbox-baby](https://github.com/luisiacc/gruvbox-baby) — baby reference

## License

MIT for this packaging and skill text. Upstream palettes remain under their licenses (see `LICENSE`).

## Related

- [sai-harness](https://github.com/nakamotosai/sai-harness) — personal Claude Code harness notes
- Site: [saaaai.com](https://saaaai.com)
