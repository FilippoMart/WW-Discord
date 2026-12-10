# WW Discord Stats — project guide

Static, client-side stats website for Filippo's Discord-run Werewolf ("Lupus in Tabula") games. No backend: the whole site is one `index.html` that loads `data.sqlite` via sql.js (SQLite compiled to WASM) and queries it in-browser. Live at https://filippomart.github.io/WW-Discord/, deployed via GitHub Pages from this repo (`https://github.com/FilippoMart/WW-Discord.git`, branch `main`).

## Files in this repo

- `index.html` — the entire site (HTML + inline CSS + inline JS, sql.js from CDN).
- `data.sqlite` — the database the site reads. Must be regenerated and copied here after every data change (see pipeline below).
- `WWDiscordtemplate.xlsx` — the source-of-truth spreadsheet (sheets: `Giocatori`, `Ruoli`, `GPR`, `PRuoliPoss`, `PNotes`, `PWin`, `POverrides`, `PModalita` — see schema below). Committed here so the whole pipeline is portable across machines; edit this copy (or keep a working copy at `C:\Users\filip\Documents\_Filippo stuff\Giochi\ww\WWDiscordtemplate.xlsx` in sync with it — that's the path `scripts/xlsx_to_sqlite.py` reads from by default, adjust `SRC` if working from the repo copy directly).
- `scripts/xlsx_to_sqlite.py` — rebuilds the sqlite (and a `.sql` dump) from the xlsx source of truth. Re-run after every xlsx edit.
- `docs/` — rulebook PDFs (RegoleDueLune, RegoleTreLune, RuoliDueLune, RuoliTreLune), just reference material, not part of the pipeline.

## Pipeline: how to add or change data

1. Edit `WWDiscordtemplate.xlsx` (sheets: `Giocatori`, `Ruoli`, `GPR`, `PRuoliPoss`, `PNotes`, `PWin`, `POverrides`, `PModalita` — see schema below). Typically done via one-off openpyxl scripts rather than by hand.
2. Run `python scripts/xlsx_to_sqlite.py`. It reads the xlsx and writes `WWDiscordtemplate.sqlite` + `.sql` into the **parent** folder (`ww/`, not this repo) — that's deliberate, keeps the repo from tracking a second copy. If working purely from the repo copy of the xlsx, point `SRC` at `website/WWDiscordtemplate.xlsx` instead.
3. Copy the regenerated sqlite into this repo: `cp "../WWDiscordtemplate.sqlite" data.sqlite`. Also copy the edited xlsx back into `website/WWDiscordtemplate.xlsx` if you edited the working copy outside the repo, so the repo copy stays in sync.
4. Verify in a browser (see "Testing changes" below) before committing.
5. `git add`, commit, push. GitHub Pages redeploys automatically (check the Actions tab if the site doesn't update — a "build succeeded, deploy failed" hiccup has happened before; an empty commit retriggers it).

## Data model (sqlite schema)

- `players(nick PK, nome, alias)` — nick is the Discord handle, nome is the real first name (kept clean, shown everywhere: game composition, RC catalog, etc.). `alias` is an optional alternate nickname (e.g. Andrea's "Lippo") shown **only** in the Storico giocatore dropdown as `nome (alias) (nick)` — never appended to `nome` itself, so it doesn't leak into other views.
- `roles(ruolo PK, aura, misticismo, fazione, ombra, espansione, set_lune)` — `fazione` is a comma-separated list of win-condition tokens (e.g. `"Villaggio, Mistici, Criminali, Inquisizione"` for a composite role, or a single token like `"Capobranco"`). `ombra` is `Ombra` / `Aiutante` / `Non Ombra`.
- `games(play PK, modalita)` — play id format is `YY-MM-DD_n` (e.g. `26-07-14_1`), chosen so lexicographic sort = chronological sort. `_n` increments for multiple games the same day. For a multi-day game (e.g. async Discord play spread over several real days), use the **end date** (when it concluded) for the play id, and note the actual date span in `game_notes`. `modalita` values so far: `'Discord Live'` (synchronous Discord session — the historical default, renamed from plain `'Discord'`), `'In persona Live'` (in-person; renamed from plain `'Live'` 2026-10), `'Discord in real time'` (a one-off async/slow-burn Discord game spanning multiple days). Ask the user which applies to anything not stated. Shown in Composizione partita, and always the un-filtered `games` table itself (see "Discord Live filtering" below).
- `assignments`, `game_wins`, `game_notes`, `game_ruoli_possibili`, `fazione_overrides` — **these are VIEWS**, not tables; see "Discord Live filtering" below for what they actually point at.
  - `assignments(play, nick, ruolo)` — one row per player per game (plus a `ruolo = 'MASTER'` row identifying that game's moderator, excluded from all stats via `WHERE ruolo != 'MASTER'`).
  - `game_wins(play PK, win, win_ruoli)` — `win` is the free-text winning fazione(s) for that game (e.g. `"Villaggio, Mistici"`, `"Capobranco"`); `win_ruoli` is the comma list of specific role **names** credited with the win that game.
  - `game_notes(play PK, notes)` — free text, e.g. "Angelo di X, Giulietta di Y", vampirization events, Monaco's checks. This is the raw material `fazione_overrides` gets derived from.
  - `game_ruoli_possibili(play PK, ruoli_possibili)` — the ruleset/role-pool description for that game. Default when unspecified: **"2 lune SÌ Capobranco Maledetto, Fanatico, Giullare Modificato"** (standard since 2026-11-26).
  - `fazione_overrides(play, nick, fazione_finale)` — see "Condizioni Vittoria Finale" below.

## Discord Live filtering (important — affects every stats query)

The user asked (2026-09) that **all aggregate statistics only count `modalita = 'Discord Live'` games** — `'In persona Live'` and one-off modes like `'Discord in real time'` get saved to the database but must not move any ranking, percentage, or count on the site.

Implementation: the real data lives in tables named `assignments_all`, `game_wins_all`, `game_notes_all`, `game_ruoli_possibili_all`, `fazione_overrides_all` (populated by `scripts/xlsx_to_sqlite.py`, unfiltered, every game ever entered). On top of those sit SQL **views** with the plain names (`assignments`, `game_wins`, `game_notes`, `game_ruoli_possibili`, `fazione_overrides`), each `JOIN`ed against `games` and filtered to `modalita = 'Discord Live'`. Every stats-computing function in `index.html` queries the plain (filtered) names and needs no per-function changes to respect the rule.

The exceptions are `showGameComposition()` (the "Composizione partita" lookup), and the per-game *listing tables* of `showPlayerHistory()` (Storico giocatore) and `showRoleHistory()` (Storico per ruolo): these query the `_all` tables and show EVERY game with a **Modalità** column (user request, 2026-10), while all stats/percentages/charts computed in those same functions still use only the `'Discord Live'` rows (`rows = allRows.filter(...)` / `live`). `showGameComposition()` explicitly queries the `_all` tables — it's meant to show *any* game regardless of mode, since the user still wants to look up and save Live/other-mode games even though they're excluded from stats. The `games` table itself is never filtered (it has to list every game, including non-Discord-Live ones, for the game picker and the Modalità filter dropdown).

**Runtime-selectable modalità for "Statistiche rapide" (2026-10).** The views don't hardcode `'Discord Live'` any more: they filter on the one-row table `filtro_modalita(valore)` (default `'Discord Live'`; the special value `'__ALL__'` disables filtering, `'__LIVE__'` = "Tutte Live" = Discord Live + In persona Live). The dropdown `#statsModalita` in the Statistiche rapide panel (default Discord Live) is read by `runStat(fn)`, which sets `filtro_modalita` just for the duration of that one quick-stat button, then resets it to `'Discord Live'` in a `finally`. Everything else (player/role history stats, etc.) therefore always sees Discord Live. New quick-stat buttons must be wired as `onclick="runStat(showX)"`.

**If you add a new stats-facing query, query the plain table names (the filtered views), not `_all`.** If you need to show a specific game's raw data regardless of mode (like Composizione partita does), use the `_all` tables explicitly.

## How a win gets credited (important, easy to get wrong)

For each assignment, take the **final** fazione tokens (role's `fazione`, or the override if one exists — see below) and check whether they overlap with the game's `win` tokens:
- If the role's fazione is a single atomic token (e.g. `"Villaggio"`), it's credited if that exact token string appears in `win`.
- If the role's fazione is a multi-token set that **exactly matches** one of five composite signatures (Città, Branco, Traditore, Ghoul, Megera — see `COMPOSTE` in `index.html`), it's bucketed under that composite instead of its atomic tokens, and credited simply if the role **name** appears in `win_ruoli` (no token-overlap check needed for composites).

**Do not use a blanket rule like "helper roles always win when the wolves win."** Always check the specific role's fazione tokens (visible in the site's "Ruoli e Condizioni (RC)" catalog) against what actually won. It usually agrees with the loose rule, but not always, and the token check is the one that's actually correct.

**Standing rule — Villaggio win implies Mistici win when no Inquisizione is in the game:** whenever `win` includes `Villaggio` and no player's fazione (final) includes `Inquisizione` (i.e. no Inquisitore in that game), `win` must also include `Mistici`, crediting every Mistici-fazione role that game (Veggente, Mago, Guaritore, Strega, etc.) even if not separately mentioned. Apply this automatically for every new game — don't wait to be told.

## Condizioni Vittoria Finale (fazione_overrides)

A role's fazione at game start isn't always its real win condition — mid-game events change it. When adding a new game, always re-read the notes for these five patterns and add a row to `POverrides` (play, nick, fazione_finale) for each match, before regenerating the sqlite:

| Note pattern | Affected player | fazione_finale |
|---|---|---|
| "Giulietta di X" | whoever plays role X (Giulietta's Romeo) | `Romeo` (new atomic token, not tied to any role) |
| "X gildato/a" | X | `Criminali` |
| "X vampirizzato/a" | X | `Vampiro` |
| "Contadino Lupo svegliato" | the Contadino Lupo player | `Capobranco, Lupo Reietto` (exactly the Branco composite signature) |
| "Fanatico di/del/della X" | the Fanatico player | whatever role X's own (possibly also-overridden) fazione is, looked up from that same game's assignments |

Note: "Angelo di X" does **not** trigger an override — only Giulietta's target does. Becchino has no override rule; its win condition stays genuinely variable.

In `index.html`, `atomicTokens` has `'Romeo'` added manually (since no role literally has that fazione), and `IMPLOSE_GROUPS.Amanti` includes it. `IMPLOSE_GROUPS` currently:
```
Umani:    Mistici, Villaggio, Criminali, Inquisizione, Città
Ombre:    Capobranco, Lupo Reietto, Lupo Solitario, Vampiro, Negromante, Nosferatu, Posseduto, Branco
Aiutanti: Traditore, Megera, Ghoul
Amanti:   Angelo, Giulietta, Romeo
Afazione: Pazzo, Giullare, Viaggiatore
```
Becchino is excluded from all groups (variable condition, no override rule). Fanatico is never a group member directly — once overridden, its games land in whichever group its target's fazione belongs to.

## Site-wide conventions

- **Wilson score lower bound** (95% CI, z=1.96) is the standard ranking metric everywhere, not raw win %. Tiebreak chain for every Wilson-ranked table: **Wilson score desc → numerator (wins) desc → denominator (games) asc**. See `wilsonLowerBound()` / `sortByRate()` in `index.html`.
- Leaderboards generally require a minimum sample size before a player appears (5 games for %Ombra/%Cattivo/Dark Souls, 50 opponents faced for %Underdog) — check the relevant `showX()` function for the exact threshold before adding a new one.
- **Dark Souls** (`showCattiviInnati()`) — win rate specifically *as a Cattivo* (Ombra + Aiutante roles), i.e. among games played with a Cattivo role, how often that specific role's win condition was actually met. Min 5 Cattivo games played, Wilson-ranked like everything else.
- Play IDs: `YY-MM-DD_n`, always verify lexicographic order still matches chronological order after adding a game.
- The "Composizione partita" game picker is a native `<select>` with one `<optgroup>` per month (label e.g. "Luglio 2026"), most recent month and most recent game within it first — see `populateGameSelect()`. This replaced an earlier custom autocomplete text input that had mobile/cross-browser reliability problems; don't reintroduce a custom widget without a specific reason.
- Player history includes a cumulative **% Underdog** line chart (`underdogChartSvg()`, plain inline SVG, no chart library) — the running Giocatori-Battuti/Giocatori-Affrontati rate game-by-game in chronological order, not the per-game value. The first 5 games of each player's own history are skipped (too noisy / settling period) — this is per-player, not a global "first 5 games in the database" cutoff. X-axis labels: one per calendar month at that month's first point (format `YY-MM`), plus the very last point always labeled with its full day (`YY-MM-DD`).

## Ruoli Possibili formatting convention

Items within a clause are comma-separated, with no comma right before the "NO"/"SÌ" keyword. "NO" and "SÌ" are always uppercase and every item is capitalized (Amanti, Faida, Inquisizione, Megera). "faida lupi" is written as just "Faida". Items after NO: **Giullare always first** if present, then the rest alphabetically. Items after SÌ: purely alphabetical. Only one NO clause and one SÌ clause, merging repeats. Example: `"2 lune NO Giullare, Vampiri SÌ Faida, Fanatico"`. Default when unspecified: `"2 lune SÌ Capobranco Maledetto, Fanatico, Giullare Modificato"`.

## Testing changes locally

Serve the folder (e.g. `python -m http.server 8532` from inside `website/`) and open it in a browser. The page fetches `data.sqlite` once on load — after regenerating it, a normal refresh may serve a stale cached copy. To force a reload in a JS console / automated check:

```js
(async () => {
  const SQL = await initSqlJs({ locateFile: file => `https://sql.js.org/dist/${file}` });
  const resp = await fetch('data.sqlite?bust=' + Date.now(), {cache: 'no-store'});
  const buf = await resp.arrayBuffer();
  db = new SQL.Database(new Uint8Array(buf)); // bare `db`, NOT `window.db` — the page declares `let db` at script scope, and window.db is a different binding that the page's own functions won't see
})();
```

## Git push note

The first push from a fresh environment may need an interactive browser popup for GitHub auth (Git Credential Manager) — if a push hangs or fails silently in an automated context, it may need to be run manually once by Filippo; after that the cached credential works fine.

## Player labels (display)

Every place that shows a player must use `playerLabel(nick)` (defined in `index.html`): `nome (alias)` if the player has an alias, else `nome (nick)`. Same as the Storico giocatore dropdown. Never build `nome (nick)` by hand in a new stat/table.

## Storico giocatore: tabella "Con gli altri giocatori"

`otherPlayersTableHtml(nick)` (Discord Live only). Same faction = the two players' FINAL win conditions share at least one token, with Villaggio = Mistici when no pure-Inquisizione role is in the game, and Giulietta = Romeo. Winning Buddies = Wilson lower bound of (won together / same-faction games). Worst Enemies = Wilson lower bound of (games the selected player lost against them / different-faction games). Default sort by Winning Buddies; clicking either of the two headers re-sorts (standard Wilson tiebreak, empty rows last).

Role pool rule (user, 2026-12): when "Giullare Modificato" is in the SÌ clause, "NO Giullare" is implicit and must be left out (keep any other NO items).
