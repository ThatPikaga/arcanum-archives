# The Arcanum Archives

A rune-arithmetic puzzle game set in a sealed magical archive. Nine doors, three
chambers, ten runes — and two lives.

Made with [Omarchy](https://omarchy.org)'s **Game Vibes** app, the desktop's
one launcher for games made this way. It installs and plays like any other Game
Vibes game, but nothing about it depends on Omarchy: it is a single HTML file
that runs in any modern browser.

![The Arcanum Archives](icon.svg)

## The game

Nine sealed doors wait in the dark. Each bears two triangular wards: three corner
runes that must add up to the number at the heart of the seal. One corner of each
triangle is hidden — turn its rune dial to the value that completes the sum, then
inscribe both answers to open the door.

Getting the sum right is only half of it. Every chamber adopts its own alphabet
of ten runes and shuffles which value each sign carries, so you have to read the
runes rather than memorise them. Press **J** for the journal: it holds the
current tally and the value of every rune.

Some wards don't count plainly. A door's tally may be *twos*, *threes* or
*fives* — every rune counts that many times — or *backwards*, where the first
rune is nine and the last is nothing. The tally is written above the seal.

### Chambers

| Chamber | Doors | What changes |
| --- | --- | --- |
| I — The Apprentice Vault | Door of First Light · of Quiet Embers · of the Kindled Seal | Every rune is labelled with its number. A tally of twos waits on the last door. |
| II — The Scholar Wing | Door of the Waxing Moon · of Seven Lanterns · of the Written Word | The wards no longer speak: read the rune values from the journal. Tallies of threes and fives appear. |
| III — The Arcanist Sanctum | Door of the Hollow Star · of the Ninth Hour · The Last Door | The hardest sums, and the only chamber where wards may count **backwards**. No numerals, no whispers — only the arithmetic. |

### Losing and scoring

A wrong answer draws a serpent's bite and costs one of your **two lives**. A
second wrong answer is *Avada Kedavra*, and the archive closes. Unsealing a door
is worth **100 points**, and a door opened without a single mistake earns a
further **50** for a clean inscription. The game is won when all nine doors are
open; your best score is kept between sessions, along with an unfinished
archive, so you can close the game mid-run and pick it up later at the door you
left off. Press **N** on the title or end screen to begin a fresh archive.

## Controls

| Key | Action |
| --- | --- |
| ← → / A D | Choose a dial |
| ↑ ↓ / W S | Turn the chosen dial |
| 0–9 | Set the dial's rune directly |
| Click | Pick a rune, press **Inscribe** |
| Enter / Space | Inscribe both answers |
| J | Open the rune journal |
| Esc / P | Pause, resume, back to the game list |
| M | Sound on or off |
| ? | Help |

The mouse works for everything: click a dial to select it, use the on-screen
arrows, or type digits.

## Installing on Omarchy

Game Vibes installs a game from a git repository with `index.html` and
`icon.svg` at its root — this one:

```bash
omarchy games vibes install https://github.com/ThatPikaga/arcanum-archives.git
```

Or from the menu: **Install → Gaming → Game Vibes**.

It lands in `~/Games/vibes/arcanum-archives/`, appears in the app launcher
(Super + Space → Game Vibes), takes the colours of your current Omarchy theme,
and updates later with `omarchy games vibes update`.

## Running it anywhere else

The game is one self-contained page; the only thing it needs is three.js. Game
Vibes keeps a copy beside the games, which is why the file loads
`../three.min.js`. To play it outside Game Vibes, put `index.html` in a folder
with `three.min.js` one level above it:

```bash
git clone https://github.com/ThatPikaga/arcanum-archives.git
cd arcanum-archives
mkdir -p ~/arcanum/game
cp index.html ~/arcanum/game/
cp ~/Games/vibes/three.min.js ~/arcanum/three.min.js   # or any three.js 0.180 build
xdg-open ~/arcanum/game/index.html
```

Without Game Vibes handing it a theme, the game falls back to its own dark gold
palette. It needs WebGL and a keyboard, and runs offline — it fetches nothing.

## Licence

MIT. See [LICENSE](LICENSE).
