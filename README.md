# Ghi language packs

Data that the Ghi note app downloads the first time a feature needs it, so the
app itself stays small. Today: the spelling packs of **Làm gọn** (Tidy up), the
one-tap clean-up of a note.

| Pack | What it does | Download |
|---|---|---|
| `spell-vi` | Puts back Vietnamese tone and vowel marks that a photo or a keyboard got wrong (syllable bigram model) | about 7 MB |
| `spell-en` | Fixes English words the dictionary does not know (word frequencies and a word list) | about 1 MB |

The app code is in a separate, private repository (`quick_note`, next to this
folder). This repository holds only data, its build output and its sources'
licences. Nothing here runs on its own.

## Layout

```
manifest.json        what the app reads first: every pack, its version, size and URL
dist/                built .pack files (not in git; uploaded as release assets)
LICENSES.md          where each pack's data comes from, and under which licence
```

## How the app finds a pack

1. The app fetches `manifest.json` from this repository's `main` branch:
   `https://raw.githubusercontent.com/thanhcanhit/ghi-language-packs/main/manifest.json`
   (at most once a day; it keeps the last copy).
2. When a feature needs a pack that is missing (for example the iron of Làm gọn
   on Vietnamese text), the app asks once: "Sửa dấu tiếng Việt cần tải 7 MB".
3. On yes, it downloads the pack's `url` (a release asset of this repository),
   unpacks it into its own storage and checks the sizes against the manifest.

The app never needs a pack to work: without one, Làm gọn still tidies, only
without the spelling step.

## `manifest.json` (example values)

```json
{
  "schema": 1,
  "packs": [
    {
      "id": "spell-vi",
      "version": 1,
      "bytes": 7215762,
      "files": {"vi.syl": 2012345, "vi.bi": 26627524},
      "url": "https://github.com/thanhcanhit/ghi-language-packs/releases/download/packs-1/spell-vi-1.pack"
    }
  ]
}
```

- `id`: what the app asks for. `version`: a whole number, raised on every
  rebuild of that pack; the app replaces an older copy when it next needs it.
- `bytes`: size of the `.pack` file (shown to the person before they agree).
- `files`: the files inside and their sizes after unpacking (checked).
- `url`: a file of release `packs-N`; it never changes for a given id and
  version (releases are kept).

## `.pack` format

A gzip file. Inside: the ASCII bytes `GHIPACK1`, a little-endian `uint32` file
count, then per file a `uint16` name length, the UTF-8 name, a `uint32` size and
the bytes. gzip's own checksum covers corruption; the sizes in the manifest
cover a wrong or truncated file.

## Building and publishing packs

One command, from the app repository (`../quick_note`):

```sh
tool/publish_packs.sh ../ghi-tidy-spike/data/mix
```

It rebuilds every pack, and when any changed: raises that pack's version,
creates **one** release `packs-N` (N one more than the last) holding every new
`.pack`, then commits and pushes `manifest.json`, after the files exist, so the
app never sees a URL that is not there yet. Unchanged packs keep pointing at the
release they came from; old releases stay, so installed apps keep working.

Needs the GitHub CLI logged in once (`gh auth login`).

By hand (the same steps): `python3 tool/build_spell_packs.py <counts>
<symspell_dict.txt> --out ../ghi-language-packs --release packs-N`, then a
release `packs-N` on GitHub with the new files from `dist/`, then push
`manifest.json`.

The syllable counts come from the spike in `../ghi-tidy-spike` (Vietnamese
Wikipedia and VietNews); see `LICENSES.md`.
