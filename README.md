# Senarai kata Melayu Malaysia: a Malaysian Malay word list

A word list for games, spellcheckers and other projects that want **Malaysian Malay only**, in standard Malaysian spelling.

I curated this list for my own word games. Along the way I found there was no free, Malaysian-only Malay word list that left out Indonesian words, so I decided to share it with everyone. I hope it saves you the work.

I checked the list carefully, but I may have overlooked a few words. I can't guarantee it's 100% accurate, so if you use it, please double-check it for your own needs.

## What's in it

| File | Words | What it is |
| --- | --- | --- |
| [`words/everyday.txt`](words/everyday.txt) | 1,255 | Everyday Malaysian Malay words, 3 to 8 letters, written by hand. Good for puzzle answers. |
| [`words/extra-five-letter.txt`](words/extra-five-letter.txt) | 981 | More five-letter words, chosen one by one from Wordnet Bahasa. Real words, but many are uncommon: good for accepting a player's guess, not for answers. |
| [`words/more-roots.txt`](words/more-roots.txt) | 5,279 | More root words of any length: everyday, formal, technical and religious words in use in Malaysia, and loanwords in Malaysian spelling (*kempen*, *ekzos*, *biasiswa*). |
| [`words/affixed-forms.txt`](words/affixed-forms.txt) | 7,861 | Words built with prefixes and suffixes that are actually used (*berjalan*, *makanan*, *pelajar*, *kebersihan*, *dikemaskinikan*). Not every possible combination. |
| [`words/rare-words.txt`](words/rare-words.txt) | 2,664 | Less common words that a well-read Malaysian would still recognise: literary, religious, legal and school-science words (*renjana*, *tasyahud*, *mensabitkan*, *pendebungaan*), and their affixed forms. Archaic, obscure and very specialised words are left out. |
| [`words/sensitive-words.txt`](words/sensitive-words.txt) | 86 | Real words that are rude, sexual, or slurs. Kept apart so you can include or drop them in one step. Never use them as puzzle answers. |
| [`words/indonesian-blocklist.txt`](words/indonesian-blocklist.txt) | 85 | Indonesian words and spellings that are deliberately left out. |

Together the six word files hold 18,126 different words. No word appears in more than one file.

Every file is plain text, one word per line, lower case, letters a to z only (no hyphens, spaces or accents), sorted alphabetically.

## What "Malaysian only" means

Malay is written differently in Malaysia and Indonesia. Many words are shared, but many everyday words and spellings are not. This list follows Malaysian usage and the standard spelling of Dewan Bahasa dan Pustaka (DBP).

- **Malaysian words, not Indonesian ones:** *kereta* not *mobil*, *pejabat* not *kantor*, *esok* not *besok*, *tuala* not *handuk*, *basikal* not *sepeda*, *kasut* not *sepatu*.
- **Malaysian spellings:** *teksi* not *taksi*, *stesen* not *stasiun*, *televisyen* not *televisi*, *doktor* not *dokter*, *minit* not *menit*, *jadual* not *jadwal*, *wang* not *uang*.
- **Words shared by both** (like *rumah*, *makan* or *buku*) are included: they are Malaysian Malay too.

A few words in the blocklist also appear in Malaysian dictionaries as rare or literary words (*jendela*, *kamar*). They're left out because, in everyday Malaysian writing, the usual words are *tingkap* and *bilik*.

### What it leaves out

- Proper names (people, places, brands).
- Multi-word phrases and hyphenated words (*rama-rama*, *kanak-kanak*), since games usually want single words. Compounds follow DBP: *kemas kini* and *temu duga* are two words, so they're out, but *tanggungjawab*, *setiausaha* and, with a prefix and a suffix, *dikemaskinikan* are one word and are in.
- Words with -nya, -ku, -mu, -lah, -kah or -pun attached, except a few set adverbs (*akhirnya*, *sebenarnya*).
- Words used only in a regional dialect (Kelantan, Sabah, Sarawak and so on). Also archaic and very obscure words, even when a dictionary lists them. Less common words that people still recognise are in `rare-words.txt`.
- Words with fewer than 3 letters. `everyday.txt` and `extra-five-letter.txt` also stop at 8 letters; the other files have no limit.
- Rude and sexual words and slurs, except in `sensitive-words.txt`.
- In `everyday.txt` only: a few words that are unkind as puzzle answers (*babi*, *anjing*, *bodoh*, *bunuh*, *mati*, *darah*).

## How it was made

1. **Written by hand.** `everyday.txt` started as a list of everyday Malaysian words, grouped by topic: home and family, food, body, nature, animals, town and travel, school, work and money, clothes and things, time, numbers and colours, describing words, doing words and small words.
2. **Checked against Wordnet Bahasa.** Each word was compared with [Wordnet Bahasa](https://wn-msa.sourceforge.net/), which tags words as Malaysian, Indonesian or both. Wordnet Bahasa was used as a check and a source of ideas, never copied wholesale. Its tags are not reliable enough on their own: many Indonesian-only words (*mobil*, *kantor*, *bioskop*) are tagged as shared, and some Malaysian words (*kancil*) are tagged as Indonesian.
3. **Indonesian forms removed.** Anything in the blocklist was taken out.
4. **Extra five-letter words.** The words in `extra-five-letter.txt` were taken from Wordnet Bahasa's Malaysian and shared entries, ranked by how many meanings each has, then reviewed by hand to remove Indonesian forms, names and words that aren't Malay.
5. **More roots and affixed forms.** For `more-roots.txt` and `affixed-forms.txt`, about 50,000 candidate words from Wordnet Bahasa and from a dictionary-derived word list were judged one at a time. A word was kept only if it is in real everyday or formal use in Malaysia, in Malaysian spelling. About four in five candidates were rejected, mostly as obscure, dialect or Indonesian. Words written from scratch by topic (food, kuih, plants, animals, festivals, technology and so on) were added the same way. The dictionary-derived list was used only to check words and find candidates. It was not copied.
6. **Rare and sensitive words.** The remaining ~23,000 candidates from the dictionary-derived list were judged again with a wider rule: keep any genuine standard Malay word, however rare, and put rude and sexual words in their own file. About two in three were still rejected, as Indonesian, dialect-only, misspelt, or impossible to place. The rare words were then cut again to the ones a well-read Malaysian would recognise (7,790 down to 2,664), which dropped old hikayat words, obscure plant and fish names, and rare affixed forms.
7. **Reviewed by a Malaysian speaker** before release.

## Known limits

- It isn't complete. A full Malaysian dictionary has many more words, especially rare, literary and dialect ones, which were left out on purpose. A game using the list may still reject a real word.
- Affixed forms cover the forms in common use, not every combination the grammar allows.
- Some colloquial forms sit alongside the standard ones (*dulu* and *dahulu*, *saja* and *sahaja*).

Corrections and additions are welcome: open an issue or a pull request, and say for each word whether it's missing, Indonesian, misspelt or too obscure. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) first.

## Licence

The word lists `everyday.txt`, `more-roots.txt`, `affixed-forms.txt`, `rare-words.txt`, `sensitive-words.txt` and `indonesian-blocklist.txt` are © dhiyafaris and contributors, and released under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and change them for any purpose, including commercial use, as long as you give credit.

`extra-five-letter.txt`, and part of `more-roots.txt` and `affixed-forms.txt`, are selected from Wordnet Bahasa, which is released under the MIT licence. These selections are shared under CC BY 4.0 too. Wordnet Bahasa's copyright and permission notice is in [`LICENSE-WORDNET-BAHASA.txt`](LICENSE-WORDNET-BAHASA.txt): please keep that file with the word lists when you share them, and credit Wordnet Bahasa.

Suggested credit:

> Malaysian Malay word list by dhiyafaris and contributors, CC BY 4.0. Includes words selected from Wordnet Bahasa (Nanyang Technological University).

The full licence text is in [`LICENSE`](LICENSE). The licence covers the whole folder; the copyright line and the Wordnet Bahasa credit above are the attribution it asks for. The Wordnet Bahasa notice is in [`LICENSE-WORDNET-BAHASA.txt`](LICENSE-WORDNET-BAHASA.txt).
