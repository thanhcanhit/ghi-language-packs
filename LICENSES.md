# Where the data comes from

`LICENSE` (MIT) covers this repository's own text. The pack data does not fall
under it: each pack keeps the licence of its sources, below.

Each pack is derived data (counts and word lists), built by
`quick_note/tool/build_spell_packs.py`. The packs keep the licences of their
sources.

## `spell-vi`

Vietnamese syllable and syllable-pair counts.

- **Vietnamese Wikipedia** (article dump, part 1), © Wikipedia contributors,
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Source:
  https://dumps.wikimedia.org/viwiki/
- **VietNews** (`harouzie/vietnews` on Hugging Face),
  [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).

Because part of it comes from Wikipedia, the `spell-vi` pack is distributed
under **CC BY-SA 4.0**.

## `spell-en`

- **SymSpell English frequency dictionary** (`frequency_dictionary_en_82_765.txt`,
  shipped with SymSpell and symspellpy), © Wolf Garbe,
  [MIT](https://github.com/wolfgarbe/SymSpell/blob/master/LICENSE).
- **SCOWL word lists** (as packaged by Debian: `wamerican`, `wbritish`),
  © Kevin Atkinson and others, SCOWL licence (permissive; see
  http://wordlist.aspell.net/scowl-readme/).
