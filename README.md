# loop

An offline-first, single-file browser playground that gives Grade 8 absolute beginners a native-language logic on-ramp to programming through text adventure games. `index.html` is the entire application: no install, no build step, no server-side dependency, no internet required.

## Launch

Open `index.html` directly in a browser, or serve the directory:

```sh
python3 -m http.server 8000 --bind 0.0.0.0
```

## Architecture

- **Execution engine** — quote-safe tokenizer, recursive-descent expression parser (PEMDAS, parentheses, full comparisons, `en`/`of`/`nie` and `futhi`/`noma`/`hhayi`), block parser, and async interpreter for `as`/`anders`/`einde` and `herhaal N keer`/`einde`.
- **Language packs (`RAW_PACKS`)** — swappable vocabulary with `inherits` + merge resolution, `primary` / `aliases` / `deprecated` terms, `typoAliases`, `quickChoices`, starter + broken demo programs, and structured `Slimme Hulp` coach templates. Ships with `af-ZA` and `zu-ZA`.
- **Master Interface Language Switcher** — `uiLangSelect` in the header localizes the whole shell (`document.documentElement.lang`, header/toolbar, tabs, pane headers, placeholders, aria-labels, accessibility cards/toggles, preset & wipe statuses, runtime prefixes `[WYS]`/`[VRA]`/`[ANTWOORD]`/`[HULP]`/`[OK]`, summary report, and `speechSynthesis` `u.lang`). UI locale is decoupled from the code pack; the optional **Sync interface with language pack** toggle in Toeganklikheid couples them when desired. `af-ZA` is the deterministic fallback and unknown keys render as the key itself, never `undefined`.
- **Feedback layers** — `Reggestel:` quote-safe typo/alias auto-correct with a calm banner (plus `Strenger modus` to turn it off, and an ambiguity rule that asks instead of guessing), and `Slimme Hulp` context-aware coach cards with one-click `Pas regstelling toe` + `Ontdoen`.
- **Accessibility & classroom ops** — persistent `Toeganklikheid` settings with safe `localStorage` wrappers, teacher preset, class wipe, block guides, keyword chips, choice buttons, text scaling, high contrast, colour-blind palettes, dyslexia mode, reduced motion, focus mode, and `.loop` / summary export with timestamped filenames.

## Language essentials

`=` stores, `==` compares; symbols (`==`, `!=`, `>=`, `<=`, `>`, `<`, `+`, `-`, `*`, `/`, `#`, `"..."`) stay universal. Indentation is visual/optional; `einde` / `phela` closes blocks explicitly. Identifiers are case-insensitive and protected from keyword auto-correction. Text inside `"..."` is never auto-corrected.

## Stakeholder risks and mitigations

See [RISKS.md](RISKS.md) for curriculum/pushback, TTS voice availability, shared-PC file collisions, and scope control.
