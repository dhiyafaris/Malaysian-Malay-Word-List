# Contributing

Thank you for helping improve the Malaysian Malay word list! Corrections and additions are welcome.

## The main rule: Malaysian Malay only

This list is for Malay as written in Malaysia, in the standard spelling of Dewan Bahasa dan Pustaka (DBP).

- **No Indonesian words or spellings**, even if Malaysians would understand them: *kereta* not *mobil*, *esok* not *besok*, *teksi* not *taksi*, *doktor* not *dokter*.
- **No dialect-only words** (Kelantan, Terengganu, Sabah, Sarawak and so on) unless they are also standard Malay.
- **Check [`words/indonesian-blocklist.txt`](words/indonesian-blocklist.txt)** before suggesting a word. Words there were left out on purpose.

If you're not sure a word is Malaysian, please say so in your issue or pull request rather than leaving it out.

## Which file a word goes in

| File | For |
| --- | --- |
| `everyday.txt` | Common everyday words, 3 to 8 letters, that most Malaysians know. These are used as puzzle answers, so no rude or unkind words. |
| `extra-five-letter.txt` | Other five-letter words. |
| `more-roots.txt` | Other root words of any length (*kerusi*, *kempen*, *biasiswa*). |
| `affixed-forms.txt` | Words with prefixes and suffixes that are really used (*berjalan*, *makanan*, *kebersihan*). |
| `rare-words.txt` | Less common words that a well-read Malaysian would still recognise: literary, religious, legal or school-science words. |
| `sensitive-words.txt` | Rude or sexual words and slurs. |

A word should appear in only one file.

## Format

- One word per line, lowercase, letters a to z only. No hyphens, spaces or accents.
- Keep each file sorted alphabetically.
- No proper names (people, places, brands), abbreviations, or words with *-nya*, *-ku*, *-mu*, *-lah*, *-kah* or *-pun* attached.
- Compounds follow DBP: *kemas kini* and *temu duga* are two words, so they're left out. *Tanggungjawab*, *setiausaha*, and compounds with both a prefix and a suffix (*dikemaskinikan*) are one word, so they can go in.

## How to contribute

- **Not comfortable with GitHub?** Open an issue and list the words. For each word, say whether it's missing, Indonesian, misspelt, too obscure or offensive, and which file it belongs in if you know.
- **Pull requests:** edit the right file, keep it sorted, and say briefly why in the description. Smaller pull requests (one topic at a time) are easier to review.

Every change is reviewed before it's added, to keep the list Malaysian only.

## Licence

By contributing, you agree that your contribution is shared under the same licence as the rest of the project, [CC BY 4.0](LICENSE), and that you have the right to share it. Please don't copy words wholesale from dictionaries or other lists whose licence doesn't allow it.
