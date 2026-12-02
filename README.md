# Open Catalan Word Bank

9,941 common Catalan words, graded into four learner levels, each with its part of speech, a short English meaning and, for 1,674 of them, a real example sentence with its English translation. Free to use, share and adapt under [CC BY-SA 4.0](LICENSE).

It is the word list behind **Paraula del dia**, a free app that teaches one Catalan word a day:

- 🌐 Website: [paraula-del-dia.oli.zone](https://paraula-del-dia.oli.zone)
- 💬 Telegram bot: [@paraula_del_dia_bot](https://t.me/paraula_del_dia_bot)

## Why

Paraula del dia started from a simple idea: one word a day is enough to keep a language alive in your head. Every morning a learner gets a word at their level, a real sentence with every word explained, the verb of the day, and a question to answer in Catalan, with a friendly tutor that corrects them. Learners can choose to share their answers anonymously, and those answers help the word library grow.

To pick the right word for each learner we needed an open, graded list of Catalan vocabulary with meanings and examples. We could not find one, so we built it from open data, and now we are sharing it so that teachers, app makers, researchers and learners can use it too.

## What's inside

| Level | Code | CEFR (approx.) | Frequency rank | Words | With example |
|---|---|---|---|---|---|
| Bàsic | `basic` | A1-A2 | 1 to 1,200 | 1,167 | 753 |
| Elemental | `elemental` | B1 | 1,201 to 3,000 | 1,783 | 492 |
| Intermedi | `intermedi` | B2 | 3,001 to 6,000 | 2,997 | 297 |
| Suficiència | `suficiencia` | C1 | 6,001 to 10,000 | 3,994 | 132 |
| **Total** | | | | **9,941** | **1,674** |

The level names follow the Catalan certificates (Bàsic, Elemental, Intermedi, Suficiència). The CEFR column is a rough guide, not an official mapping.

By part of speech: 5,578 nouns, 2,030 verbs, 1,939 adjectives and 394 adverbs. Function words (articles, pronouns, prepositions, conjunctions) are left out on purpose.

## Files

| File | Format | Size |
|---|---|---|
| [`data/words.csv`](data/words.csv) | CSV, UTF-8, one word per row, header row | ~590 KB |
| [`data/words.json`](data/words.json) | JSON array, one word per line | ~1.5 MB |

Both files hold the same rows, sorted by frequency rank.

### Columns

| Column | Example | Meaning |
|---|---|---|
| `rank` | `1` | Frequency rank among content words (1 is the most common) |
| `lemma` | `poder` | Dictionary form of the word |
| `pos` | `verb` | `noun`, `verb`, `adjective` or `adverb` |
| `en` | `can, to be able to` | Short English meaning (up to 40 characters) |
| `level` | `basic` | `basic`, `elemental`, `intermedi` or `suficiencia` |
| `cefr` | `A1-A2` | Approximate CEFR level |
| `example_ca` | `Espere poder-ho fer.` | Catalan example sentence from Tatoeba (empty when none fits) |
| `example_en` | `I hope that I can do it.` | Its English translation from Tatoeba |

Ranks are not continuous: 59 numbers between 1 and 10,000 are unused (no word has rank 1,200, for example).

## Quick start

Python:

```python
import csv

with open("data/words.csv", encoding="utf-8") as f:
    words = list(csv.DictReader(f))

basic = [w for w in words if w["level"] == "basic"]
print(len(basic), basic[0]["lemma"], "=", basic[0]["en"])  # 1167 poder = can, to be able to
```

JavaScript:

```js
const words = await fetch("https://raw.githubusercontent.com/omerkantar/open-catalan-word-bank/main/data/words.json").then((r) => r.json());
const verbs = words.filter((w) => w.pos === "verb" && w.level === "basic");
```

## How it was made

1. **Frequency.** Every word form in the Catalan [FrequencyWords](https://github.com/hermitdave/FrequencyWords) list (OpenSubtitles 2018, top 50,000 forms) is folded into its dictionary form using Wiktionary's inflection tables (dibuixa → dibuixar). When a form could belong to two words, it goes to the headword unless the other word is clearly more common through its unambiguous forms (pot → poder, while casa stays casa).
2. **Ranking.** Dictionary forms are ranked by their total frequency, and the rank sets the level (see the table above).
3. **Meanings.** The English meaning comes from Wiktionary, by way of the [kaikki.org](https://kaikki.org) extract. When a word has an example sentence, the meaning that fits that sentence is chosen ("planxa" is "iron" in a sentence about a hot iron). Some common words have hand-checked meanings (treballar is "to work", not its rarer reflexive sense).
4. **Examples.** Each word gets the [Tatoeba](https://tatoeba.org) sentence with the easiest vocabulary that contains it: 3 to 14 words long, with no word harder than the word's own level.
5. **Clean-up.** Vulgar, slang, archaic, rare and regional-only senses are skipped, and words and sentences about violence, crime, drugs, sex, illness and toilet humour are left out, so the list is safe to use with learners of any age.

## Limits

- Frequencies come from film and TV subtitles, so the list favours spoken, everyday vocabulary over written or academic Catalan.
- Levels come from frequency alone, not from an official syllabus.
- Meanings are short glosses, not full dictionary entries. Check a dictionary such as the [DIEC](https://dlc.iec.cat) when precision matters.
- Most Tatoeba sentences are central Catalan, with some Valencian forms (such as «Espere» for «Espero»).
- Rarer words have fewer example sentences: most Suficiència words have none.

Found a mistake? Please [open an issue](https://github.com/omerkantar/open-catalan-word-bank/issues).

## License and credits

This dataset is shared under the [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) license (CC BY-SA 4.0). You may use, share and adapt it, also commercially, as long as you give credit and share your changes under the same license.

Please credit it like this:

> Open Catalan Word Bank by Paraula del dia (https://github.com/omerkantar/open-catalan-word-bank), CC BY-SA 4.0. Built from FrequencyWords, Wiktionary and Tatoeba.

It is built from these open sources, whose authors we thank:

| Source | Used for | License |
|---|---|---|
| [FrequencyWords](https://github.com/hermitdave/FrequencyWords) by Hermit Dave, from [OpenSubtitles](https://www.opensubtitles.org) | Word frequencies | CC BY-SA 4.0 |
| [Wiktionary](https://en.wiktionary.org) contributors, via [kaikki.org](https://kaikki.org) | Dictionary forms, parts of speech, English meanings | CC BY-SA 4.0 |
| [Tatoeba](https://tatoeba.org) contributors | Example sentences and their translations | CC BY 2.0 FR |

The example sentences keep their Tatoeba license (CC BY 2.0 FR); you can find each one and its author by searching for it on [tatoeba.org](https://tatoeba.org).
