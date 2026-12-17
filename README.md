# ScaffoldLens

**A text scaffolding profiler for teachers of multilingual learners**

Live tool (no sign-in required): https://robinper20000.github.io/scaffoldlens/

ScaffoldLens lets a teacher paste a classroom text and see which parts of it may need scaffolding for multilingual learners. It highlights each feature in the text and suggests a scaffold, such as pre-teaching a word, glossing a phrase or breaking up a long sentence.

The tool is being developed by a language education researcher with no formal programming training, through natural-language prompting with Claude (Anthropic). Its development is documented for the special issue *Vibe Coding for Language Studies* in *The Language Scholar* (University of Leeds).

## Current version

| Version | Date | Main changes |
| --- | --- | --- |
| v0 | 1 December 2026 | Initial rule-based analysis of vocabulary, figurative language, names and cultural references, and long or complex sentences |
| v1 | 17 December 2026 | Also detects similes after a sense verb with no article, such as "smelled like home" |

Earlier versions remain available in this repository's commit history.

## Evaluation status

ScaffoldLens is being evaluated against a human-coded benchmark of 40 English children's texts from StoryWeaver. Hand-coding of the benchmark is in progress, and no benchmark results have been reported yet.

| Version | Evaluation status |
| --- | --- |
| v0 | Benchmark scoring pending. Divergences found in initial testing are recorded in the development log. |
| v1 | Checked against v0 on the demonstration passage, 14 test sentences (see the prompt log) and the 40-case constructed test suite (see tests/test-suite.md). Benchmark scoring pending. |

Results will be added to this repository, with raw counts for every category, when scoring is complete.

## What the tool flags

| Feature | How the tool detects it | Suggested scaffold |
| --- | --- | --- |
| Less common word | Not among the 3,000 most frequent English words | Pre-teach with a picture, gesture or example sentence, and add a home-language gloss |
| Rare or borrowed word | Not among the 25,000 most frequent English words | Gloss it, show an image, and invite students who know the word to explain it |
| Idiom or figurative language | Matches a list of common English idioms, or a simile pattern ("as ... as a ...", "like a ...", or a sense verb followed by "like", as in "smelled like home") | Explain the literal and intended meaning, and compare with expressions from students' languages |
| Name or cultural reference | A capitalised word inside a sentence, or a capitalised word not found in the English word list | Build background knowledge with a photo, map or short explanation where the reference carries cultural meaning |
| Long or complex sentence | More than 20 words (adjustable), or two or more subordinating words | Break into shorter sentences, chunk during shared reading, or provide a sentence frame |

The full definitions and decision rules are in [docs/coding-scheme.md](docs/coding-scheme.md).

## How to use it

1. Open the [live tool](https://robinper20000.github.io/scaffoldlens/).
2. Paste a classroom text, or click **Load sample text**.
3. Click **Analyse text**. Hover over a highlight to see the suggested scaffold.
4. Use the scaffolding plan table below the text, or click **Copy table as CSV** to paste it into a spreadsheet.

Everything runs in the browser. No text is sent or stored anywhere.

## Testing data

The tool is tested against a benchmark of 40 openly licensed English children's texts published by Pratham Books on StoryWeaver (https://storyweaver.org.in), ten at each of four reading levels. The list of texts, with titles, authors, reading levels and links, is in [data/storyweaver-text-set.csv](data/storyweaver-text-set.csv). The texts are licensed under CC BY 4.0 by their publisher. The benchmark annotations are coded manually by the researcher using the coding scheme and will be added to this repository.

No human participants are involved in the testing.

## Documentation for reproducibility

| File | Contents |
| --- | --- |
| [docs/coding-scheme.md](docs/coding-scheme.md) | Feature categories, definitions, examples and decision rules |
| [docs/development-log.md](docs/development-log.md) | A dated record of each development session, what changed and why |
| [docs/prompt-log.md](docs/prompt-log.md) | The natural-language prompts used to generate and revise each version |
| [data/storyweaver-text-set.csv](data/storyweaver-text-set.csv) | The 40 StoryWeaver texts used for testing |
| [data/ScaffoldLens_blank_coding_log.xlsx](data/ScaffoldLens_blank_coding_log.xlsx) | Blank log for hand-coding the benchmark, with a sheet for the ten recoded texts |
| [data/ScaffoldLens_scoring_workbook.xlsx](data/ScaffoldLens_scoring_workbook.xlsx) | Blank scoring spreadsheet that calculates precision, recall and F1 from raw counts |
| [tests/test-suite.md](tests/test-suite.md) | 40 constructed test sentences, with each version's results, used to check for regressions after every change (not benchmark data) |

Every change to the tool is also recorded in this repository's commit history.

## Known limitations

The tool applies fixed rules, so it will both miss features and flag features that do not need support. For example, it treats "Centipede" in "Mr. Centipede" as a name, flags everyday words such as "grandma" as less common, and cannot tell whether a name carries cultural meaning. v1 also flags literal uses such as "looks like rain" and still misses similes after other verbs, such as "ran like the wind". Documenting these divergences, and how they change across versions, is the purpose of the study.

## Acknowledgements

Word frequency data comes from Speer, R. (2022). *wordfreq* (Version 3.0) [Computer software]. https://github.com/rspeer/wordfreq. The wordfreq data is licensed under CC BY-SA 4.0.

## Author

Robin Persad, Ontario Institute for Studies in Education (OISE), University of Toronto
robin.persad@utoronto.ca | ORCID: [0009-0003-1576-3502](https://orcid.org/0009-0003-1576-3502)
