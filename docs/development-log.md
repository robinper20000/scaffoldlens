# Development log

A dated record of each development session: what was asked for, what was produced, what went wrong and what changed.

## v0: rule-based prototype (1 December 2026)

**Goal:** Build a working baseline that teachers can use in a browser without signing in, and that later AI-assisted versions can be compared with.

**How it was built:** The researcher described the required features and categories in natural language to Claude (Anthropic), which generated a single-page web application (HTML, CSS and JavaScript). The page was then tested on sample passages and published on GitHub Pages.

**What v0 does:**

- Flags less common words (outside the 3,000 most frequent English words) and rare or borrowed words (outside the 25,000 most frequent), using the wordfreq word lists.
- Flags idioms from a fixed list of common English idioms, and similes matching "as ... as a ..." or "like a ...".
- Flags capitalised words inside sentences, and capitalised words not in the English word list, as possible names or cultural references.
- Flags sentences longer than 20 words, or with two or more subordinating words.
- Suggests one scaffold per category and produces a table that can be copied as CSV.

**Divergences observed in initial testing:**

| Text | What v0 did | What the researcher intended | Change made |
| --- | --- | --- | --- |
| "Mr. Centipede wears 21 pairs of boots" | The sentence was split after "Mr." | One sentence | Abbreviations such as Mr., Mrs., Dr. and St. no longer end a sentence |
| "Sooraj and his grandma ..." | "Sooraj" at the start of a sentence was flagged as a rare word | A name | Capitalised words not in the word list are now flagged as names or cultural references |
| "Mr. Centipede" | "Centipede" flagged as a name | A character name that is also a vocabulary item | Not changed in v0. Recorded as a known limitation |
| "grandma" | Flagged as a less common word | A familiar word for most learners | Not changed in v0. Recorded as a known limitation |

**Next steps:** Code the benchmark passages by hand, test v0 against them, then develop the AI-assisted v1.
