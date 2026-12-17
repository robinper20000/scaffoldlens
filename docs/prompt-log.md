# Prompt log

Each natural-language prompt used to generate or revise the tool is recorded here with its version number and date, so that the development process can be traced and reproduced.

## Summary

| Version | Date | AI tool | Prompt summary | Result |
| --- | --- | --- | --- | --- |
| v0 | 1 December 2026 | Claude (Anthropic) | Build a browser-based tool in which a teacher pastes a classroom text and receives highlighted features that may need scaffolding for multilingual learners (less common and borrowed words, idioms and figurative language, names and cultural references, long or complex sentences), each with a suggested scaffold. It must work without sign-in and store no text. | Single-page rule-based prototype (index.html) |
| v1 | 17 December 2026 | Claude Opus 5.5 (Anthropic) | Identify similes that use "like" without "a", such as "smelled like home", without flagging literal uses of "like". | Sense-verb simile rule added (see entry below) |

## v1, change 1: similes with "like" and no article

| Field | Entry |
| --- | --- |
| Version | v1 |
| Date | 17 December 2026 |
| Model | Claude Opus 5.5 (Anthropic) |
| Feature | Figurative language |
| Problem identified | v0 misses "smelled like home" in the demonstration passage, because its simile pattern requires "like a" or "like an". |
| Expected behaviour | Identify the expression as possible figurative language. |
| Change made | Added a rule that flags a sense or linking verb (look, seem, smell, sound, feel, taste, appear, in any tense) followed by "like" and a word, as in "smelled like home". "Like" followed by "to", a pronoun, a determiner or an -ing word is excluded, and "like" after any other verb is not matched, so preference uses ("I like mangoes") are not flagged. The flag explains that it is a possible simile and asks the teacher to check whether the comparison is figurative. Overlapping figurative flags are no longer duplicated. |
| Test performed | v0 and v1 were run side by side on the 90-word demonstration passage and 14 test sentences. The 40 benchmark texts have not been rerun, because the benchmark is still being coded. |
| Test outcome | "smelled like home" is now flagged. New correct flags: "sounded like thunder", "tasted like heaven". New false flags: "looks like rain" (means 'will probably rain') and "looked like friends" (literal resemblance), both context failures. Still missed: "ran like the wind", because "ran" is not a sense verb. |
| Constructed test suite | 17 December 2026: on the 40-case suite in tests/test-suite.md, v0 scored 29 pass, 2 partial and 9 fail; v1 scored 29 pass, 3 partial and 8 fail. v1 fixes F02 ("felt like home"); F05 ("looks like rain") moves from pass to partial. No other case changed. |
| Regression check | Literal uses of "like" are still not flagged ("I like mangoes", "We would like to go", "She likes to run", "I feel like dancing", "It looked like it would snow"). All idioms and similes detected by v0 are still detected ("butterflies in her stomach", "all ears", "as light as a feather", "like an oven"). On the demonstration passage, the only other change is that "smelled" is no longer flagged separately as a less common word, because it is now part of the simile. |

**Prompt (verbatim):**

> Goal: Identify similes that use "like" without the word "a."
> Current behaviour: The phrase "smelled like home" is not identified as figurative language.
> Expected behaviour: Flag the phrase as possible figurative language and provide an appropriate scaffold suggestion.
> Keep unchanged: Existing idiom and simile detection rules must continue to work. Do not flag ordinary literal uses of "like" as figurative language.
> Return: The complete updated HTML file.
