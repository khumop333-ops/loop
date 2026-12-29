# loop — Long-Term Risks for Stakeholders

## 1. Principal / curriculum pushback ("this isn't real programming")

**Risk:** School leadership or IT/curriculum leads may reject a native-language toy language as a detour that wastes contact time or fails to map to the formal curriculum.

**Mitigation:** Frame `loop` explicitly as a **2–6 week bridge**, not a destination. Its concepts map 1:1 onto Python/JavaScript/SQL fundamentals (assignment, comparisons, conditionals, counted loops, lists, item membership) while removing English syntax and compiler jargon on day one. The `Reggestel:` feedback banner and `Strenger modus` show a deliberate progression toward independent, standard-language coding; exported `.loop` and summary files give teachers evidence of progress for curriculum sign-off.

## 2. Uneven OS text-to-speech voices for Afrikaans / isiZulu

**Risk:** Shared lab PCs run different Windows/Linux builds with inconsistent or missing TTS voices for `af-ZA` and `zu-ZA`. Speech may sound wrong, use the wrong accent, or be silent.

**Mitigation:** Audio is **never a gate on learning**. `Praat / Lees hardop` is off by default, every spoken line is also shown in writing with text/symbol prefixes (`[WYS]`, `[VRA]`, `[HULP]`) and `aria-live` regions, `speechSynthesis` is wrapped in try/catch, and `u.lang` follows the Master UI Language so the OS picks the closest available voice. Teachers can run the entire course with sound off.

## 3. Shared-PC filename collisions and wiped state

**Risk:** Multiple learners using one lab PC can overwrite each other's exported `.loop` / summary files, and reboot-disabled profiles may wipe `localStorage`.

**Mitigation:** Downloads include a timestamp (`avontuur-<pack>-YYYYMMDD-HHMMSS.loop`, `opsomming-<pack>-YYYYMMDD-HHMMSS.txt`). `Maak skoon vir volgende leerder` removes stored learner code while preserving the teacher accessibility baseline, and all `localStorage` access is wrapped in safe try/catch so locked-down profiles degrade gracefully rather than crashing.

## 4. Feature creep beyond text adventures

**Risk:** Requests for graphics, sound effects, multiplayer, publishing, or a full IDE can bloat the single-file tool, break the no-install Lab constraint, and dilute the 2–6 week fundamentals goal.

**Mitigation:** Keep scope anchored to text adventure primitives (`wys`, `vra`, `as`/`anders`/`einde`, `herhaal ... keer`, list add/remove/contains) and accessibility/coach quality. New language packs extend `RAW_PACKS` without touching the engine; any expansion should be tested against the no-install/offline constraint and the Grade 8 learning outcomes before acceptance.
