# Copilot instructions for English Saga

English Saga is a static vocabulary trainer. All content lives in `data/saga.json`
(English → German). No build step; keep the project dependency-free.

## Task: importing new vocabulary ("New chapters" issues)

The issue contains a CSV (`English;Deutsch;Seite;Abschnitt`, semicolon separated, fields with
semicolons are quoted). Do the following in a single pull request.

### 1. Parse and clean
- Parse the CSV properly (quoted fields contain `;`). Ignore the `Seite`/`Abschnitt` columns for the output.
- Trim whitespace, collapse repeated spaces, use UTF-8 and keep umlauts/ß.
- **One write mode per text.** Normalise consistently with the existing data:
  - Verbs use the `to ...` form (`to send`), as in existing chapters.
  - **Exactly one German translation per entry** – pick the single best-matching meaning; never list
    several (`Glücksbringer; Talisman` → `Glücksbringer`), never use `;`, `,`, ` oder ` or `/` to
    separate alternatives (gender/plural hints like `Lehrer/-in`, `sein/-e` are fine).
  - Keep German gender/plural hints as in the source (`Lehrer/-in`, `Hausaufgabe(n)`).
  - Use the same spelling variant as existing chapters (British English: `colour`, `practise`).
  - Keep the original capitalisation of proper nouns and school subjects; otherwise lowercase.
  - Remove trailing punctuation (`.`, `!`, `?`, `,`, `;`) from both `en` and `translation`, also for
    phrases/sentences (`Here you are.` → `Here you are`, `Mir geht's gut.` → `Mir geht's gut`).
    Keep internal punctuation such as apostrophes, commas inside a sentence and a trailing `...`.
  - Remove stray quotes and BOM characters.
- Remove duplicates inside the CSV itself (same English text, case-insensitive). If the same English
  word has different translations, keep only the best-matching one.

### 2. Check for duplicates in existing chapters
- Compare every entry (English text, case-insensitive, ignoring a leading `to `) against **all words in
  all existing chapters** of `data/saga.json` (excluding the `bonus-phonetics` chapter).
- If an entry already exists elsewhere, do not add it again. Mention the skipped entries (and the chapter
  where they already exist) in the PR description.
- Exception: if the existing entry has a different meaning (homonym, e.g. `rubber`), keep both and say so in the PR.

### 3. Create the new chapters
- Append the chapters after the last numbered chapter and before `bonus-phonetics`.
- Ids are `chapter-N` with the next free number; titles are `Chapter N: <Good Title>`.
- Use the number of chapters requested in the issue; otherwise aim for about 25-40 entries per chapter.
- Group by theme (use `Abschnitt` as a hint) and give each chapter a short, descriptive, English title plus a
  one-sentence `description`, in the style of the existing chapters.
- Entry format, one per line: `{ "en": "...", "translation": "..." }`, 2-space indentation like the rest of the file.

### 4. Extend the phonetics chapter (`bonus-phonetics`)
- Add IPA for the new **single words** only (no phrases, sentences or `to ...` – strip the `to`).
  Use British IPA in slashes, e.g. `/ˈbɪldɪŋ/`, same style as existing entries.
- Split words out of phrases where useful (e.g. `talent show` → `talent`), skip abbreviations (`PE`, `RE`)
  and words already present in the phonetics chapter (case-insensitive).
- Append them at the end of the chapter's word list, sorted alphabetically (case-insensitive).
- Mention in the PR that the IPA is machine-generated and should be reviewed.

### 5. Validate
- Make sure `data/saga.json` is valid JSON (e.g. `node -e "JSON.parse(require('fs').readFileSync('data/saga.json','utf8'))"`).
- Chapter ids are unique, every chapter has `id`, `title`, `description`, `words`, and no word has an empty `en` or `translation`.
- No `en` value appears twice across the non-phonetic chapters.
- If the README states chapter/word counts, update them.

### 6. Clean up
- Do not commit the CSV or any other temporary file; if a CSV was added under `data/`, delete it.
- Do not change anything unrelated to the data (code, styling, workflows).
- PR description: list the new chapters (title, entry count), skipped duplicates, merged/normalised entries and the added phonetic words. Link the issue with `Closes #<number>`.
