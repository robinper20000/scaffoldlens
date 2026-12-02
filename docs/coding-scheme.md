# ScaffoldLens coding scheme

This scheme defines the features coded in the manual benchmark and detected by the tool. The researcher codes each benchmark passage by hand before testing each version of the tool, then compares the tool's output with the manual coding.

## Coding procedure

1. Read the whole passage once before coding.
2. Mark every instance of each category below. One stretch of text can belong to more than one category (for example, an idiom inside a long sentence).
3. For each instance, record the passage ID, the exact text, the category, the scaffold the researcher would suggest, and confidence (sure or unsure).
4. Recode a subset of passages after an interval of at least one week to check consistency.

## Categories

### 1. Less common word

**Definition:** A word that a multilingual learner at the passage's reading level is unlikely to know, and that matters for understanding the passage.

**Examples:** "balcony" in "decorated the balcony with clay lamps"; "indecision" in "a story about counting and indecision".

**Decision rules:** Code the word once per passage. Do not code a word whose meaning is shown clearly in the illustration on the same page or explained in the next sentence.

### 2. Rare or borrowed word

**Definition:** A word that is specialised, technical or borrowed from a language other than English.

**Examples:** "barfi" in "make coconut barfi"; "unniappams" in "stealing all the unniappams".

**Decision rules:** Code borrowed words even when students who share the source language would know them, because other students in the class may not. Note the source language where known.

### 3. Idiom or figurative language

**Definition:** An expression whose meaning cannot be worked out from its individual words, including idioms, similes and metaphors.

**Examples:** "butterflies in her stomach"; "as light as a feather".

**Decision rules:** Code the whole expression, not individual words. Do not code a phrase that is used literally.

### 4. Name or cultural reference

**Definition:** A name, place, event, food, practice or object whose meaning depends on cultural background knowledge that some learners may not share.

**Examples:** "Diwali, the festival of lights"; "Annual Haircut Day".

**Decision rules:** Code a name only when it carries cultural meaning that matters for the passage. A character's name alone is not coded. Code the reference even when the text explains it, and note that the explanation is present.

### 5. Long or complex sentence

**Definition:** A sentence that is long, or that combines several ideas through subordinate clauses, in a way that may overload a learner's working memory.

**Examples:** "When the teacher asked the class to share a favourite celebration, Priya described Diwali, the festival of lights, because her family always decorated the balcony with clay lamps, even though their apartment was small."

**Decision rules:** Code a sentence of more than 20 words, or one with two or more subordinate clauses. Dialogue split across lines counts as one sentence if it is one grammatical sentence.

## Comparing the tool with the benchmark

For each category and version, record:

- **Matches:** instances coded by the researcher and flagged by the tool.
- **Missed features:** instances coded by the researcher but not flagged by the tool.
- **False flags:** instances flagged by the tool but not coded by the researcher.

Interesting divergences are recorded in the development log, with what the tool did, what the researcher intended, and what was changed in response.
