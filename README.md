# Ludeum RPG LaTeX Template

A configurable LaTeX template for writing your own RPG **core books** and **adventures**.
Visual identity comes from themes (default: [ludeum](https://ludeum.io)); content blocks are system-agnostic.

Compiles with **XeLaTeX** (book / adventure). Cards compile with **pdfLaTeX** or XeLaTeX.

### Previews

- Rulebook sample: `book.tex` → `book.pdf`
- Adventure sample: `adventure.tex` → `adventure.pdf`
- Cards sample: `cards.tex` → `cards.pdf`

Upstream sample renders (original project): [book](https://github.com/Krozark/RPG-LaTeX-Template/blob/master/sample/book.pdf) · [cards](https://github.com/Krozark/RPG-LaTeX-Template/blob/master/sample/cards.png)

### Quick start

```sh
git clone <your-fork-url>
cd RPG-LaTeX-Template
# edit config/project.tex
xelatex book.tex
xelatex adventure.tex
pdflatex cards.tex
```

If you do not have LaTeX installed:

#### macOS (MacTeX)

```sh
brew install --cask mactex-no-gui
```

#### Ubuntu

```sh
sudo apt-get install texlive-full
```

#### Arch

```sh
sudo pacman -S texlive-bin texlive-core texlive-latexextra texlive-fontspec
```

### Configuration

| File | Purpose |
|------|---------|
| `config/project.tex` | Title, subtitle, author, logo/cover paths |
| `lib/themes/ludeum/` | Publisher theme (colors, fonts, chrome) |
| `lib/themes/game/` | Game-system overrides (rename when your system has a name) |

Load themes in the document:

```tex
\usepackage[theme=ludeum,system=game]{lib/rpg-book}
```

Optional package options: `bg=full|print|none`, `nomultitoc`, `justified`.

### Authoring blocks

- Boxes: `rpg-commentbox`, `rpg-warnbox`, `rpg-suggestionbox`, `rpg-quotebox`, `rpg-examplebox`, `rpg-titlebox`
- Tables: `rpg-table`, `rpg-table2`, `rpg-longtable`
- Creatures / NPCs: `creaturebox` with `\basics`, `\begin{rpg-traits}`, `rpg-creatureaction`
- Powers / abilities: `rpg-power` with `\powermeta`
- Legacy aliases: `monsterbox`, `rpg-spell` (prefer the new names)

### Fonts

Default theme bundles **Inter** (OFL) under `lib/themes/ludeum/fonts/`.
Place `Geist-Regular.otf` / `Geist-Bold.otf` there to match ludeum.io typography.

### Credits

- Based on [Krozark/RPG-LaTeX-Template](https://github.com/Krozark/RPG-LaTeX-Template) (MIT) — see [LICENSE.txt](LICENSE.txt).
- Ludeum brand colors and mark © ludeum.
- Icons: [game-icons.net](http://game-icons.net/), [OpenGameArt sword](http://opengameart.org/content/medieval-sword).
- Sample cover/art attributions from the upstream project remain in `sample/` and older `img/` assets where still present.

PHB-derived parchment decorations from the upstream template are **not** used by the Ludeum theme. Prefer `lib/themes/ludeum/` assets and TikZ chrome.
