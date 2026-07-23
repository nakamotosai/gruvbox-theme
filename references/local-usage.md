# Local usage inventory (author machine · 2026-07-23)

How Gruvbox already shows up across the author’s panels. Agents outside this machine can ignore paths; values are the contract.

## Shared semantic map (Theme Lab / MD Reader)

| token | classic-dark-medium |
|-------|---------------------|
| bg | `#282828` |
| bgDeep | `#1d2021` |
| surface | `#3c3836` |
| surface2 | `#504945` |
| border | `#665c54` |
| ink | `#ebdbb2` |
| inkMuted | `#a89984` |
| inkDim | `#928374` |
| accent | `#fe8019` |
| accent2 | `#fabd2f` |
| aqua/link | `#8ec07c` |
| red | `#fb4934` |
| green | `#b8bb26` |
| blue | `#83a598` |
| purple | `#d3869b` |

## Surfaces

| surface | role of gruvbox |
|---------|-----------------|
| Theme Lab shell (`F:\模板库\assets\app.css`) | Shell default = semantic map above |
| Theme Lab param panel | ink `#ebdbb2`, accent yellow `#d79921` (neutral yellow) on dark chrome |
| japan-3d-earthquake | CSS vars `--bg0/--fg/--orange/...`; depth legend blue→yellow→orange→red; dual theme gruvbox↔eva (eva not in this skill) |
| MD Reader tokens.json | `gruvbox-dark` entry matches semantic map |
| archify dark theme | Gruvbox dark for diagram chrome; light = Claude cream (not gruvbox light) |
| infocard default | `gruvbox-dark` |
| saaaai homepage demos | param panels copy Theme Lab gruvbox chrome |
| sai-logo | logos aligned to gruvbox-dark accents when branding gruvbox sites |

## Naming drift (normalized by this skill)

| local name | skill id |
|------------|----------|
| gruvbox / gruvbox-dark / data-theme=gruvbox | `classic-dark-medium` |
| hard bg `#1d2021` as only bg | `classic-dark-hard` |
| Theme Lab `--bg/--ink/--accent` | semantic colors object |

## Out of scope for this skill

- EVA neon theme (earthquake sibling)
- fm-void pure black player chrome
- paper-editorial / claude-cream magazine lights
