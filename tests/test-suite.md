# Constructed regression test suite

These 40 sentences were constructed to check ScaffoldLens behaviour across versions. They are software tests, not StoryWeaver texts, and are never counted as benchmark data or used to calculate precision, recall, F1 or coder agreement.

Each version is run on every sentence separately. A case passes when the output matches the expected behaviour for its target span. For context-sensitive cases, a partial result means the tool flagged the item but added a note asking the teacher to check the context. F08 (personification) and F10 (hyperbole) are scope checks: these features are outside the tool's defined scope, so not flagging them is a pass.

Complex sentences follow the published coding scheme: more than 20 words, or two or more subordinating words. On 17 December 2026 the expected behaviour for S01, S02, S04, S05 and S07 was revised from "flag" to "do not flag" to match this definition.

## Results (run 17 December 2026)

| Category | v0 pass / partial / fail | v1 pass / partial / fail |
| --- | --- | --- |
| Vocabulary | 8 / 0 / 2 | 8 / 0 / 2 |
| Figurative language | 6 / 0 / 4 | 6 / 1 / 3 |
| Cultural reference | 6 / 2 / 2 | 6 / 2 / 2 |
| Complex sentence | 9 / 0 / 1 | 9 / 0 / 1 |
| **Total** | **29 / 2 / 9** | **29 / 3 / 8** |

v1 fixes F02 ("felt like home"). F05 ("looks like rain") moves from pass to partial, because v1 flags it as a possible simile with a note to check the context. No other case changed, so v1 introduced no regressions on this suite.

Known issue: S02 fails because "after" is counted as a subordinating word even when it is a preposition.

## Cases

| ID | Sentence | Target | Expected | v0 | v1 | Observation |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | The exhausted farmer trudged home after sunset. | trudged | Flag as possible less common vocabulary. | Pass | Pass | trudged flagged as rare or borrowed word. Also flags exhausted and sunset. |
| V02 | The child opened the wooden door. | door | Do not flag. | Pass | Pass | door not flagged. wooden flagged as less common. |
| V03 | The class investigated how seeds grow. | investigated | Flag as possible less common vocabulary. | Pass | Pass | investigated flagged. seeds also flagged. |
| V04 | The scientist observed the habitat near the pond. | habitat | Flag as possible less common or subject-specific vocabulary. | Pass | Pass | habitat flagged. scientist, observed and pond also flagged. |
| V05 | Mina ran across the field. | ran | Do not flag. | Pass | Pass | ran not flagged. The name Mina is flagged as a less common word. |
| V06 | Dark clouds gathered as the sky became gloomy. | gloomy | Flag as possible less common vocabulary. | Pass | Pass | gloomy flagged. clouds and gathered also flagged. |
| V07 | Dad placed the cup on the table. | cup | Do not flag. | Pass | Pass | No flags. |
| V08 | Grandmother served idli for breakfast. | idli | Flag as possible rare or borrowed vocabulary; cultural-reference status is a separate consideration. | Pass | Pass | idli flagged as rare or borrowed word. Grandmother also flagged. |
| V09 | The bat flew out of the cave at dusk. | bat | Do not automatically flag solely because the word has multiple meanings. | Fail | Fail | bat flagged as less common (outside the 3,000-word list), with flew, cave and dusk. |
| V10 | The vet checked the animal's temperature. | temperature | Flag as possible subject-specific vocabulary. | Fail | Fail | temperature not flagged (within the 3,000-word list). vet flagged instead. |
| F01 | He ran like the wind across the field. | ran like the wind | Flag as possible simile. | Fail | Fail | Not flagged: ran is not a sense verb and "like the" is outside both simile patterns. |
| F02 | When she entered the room, the smell felt like home. | felt like home | Flag as possible figurative language or show Check context. | Fail | Pass | v1 flags "felt like home" as a possible simile (the v1 change). |
| F03 | Her cheeks were as red as roses. | as red as roses | Flag as possible simile. | Fail | Fail | Not flagged: the as ... as pattern requires a, an or the before the second noun. |
| F04 | I like mangoes because they are sweet. | like | Do not flag. | Pass | Pass | Literal like not flagged. |
| F05 | It looks like rain today, so we should take an umbrella. | looks like rain | Do not automatically flag as a simile; use context or show Check context. | Pass | Partial | v1 flags "looks like rain" as a possible simile with a note to check whether the comparison is figurative; the label still sits under figurative language. |
| F06 | After solving the puzzle, the last question was a piece of cake. | a piece of cake | Flag as possible idiom. | Pass | Pass | "piece of cake" flagged as idiom. |
| F07 | Add a piece of cake to each plate before serving. | a piece of cake | Do not label as figurative; use context or show Check context. | Fail | Fail | Literal "piece of cake" flagged as idiom with no context note. |
| F08 | The wind whispered through the trees all night. | The wind whispered | Flag as possible personification if included in the tool's defined scope. | Pass | Pass | Scope check: personification is outside the tool's defined scope and is not flagged. |
| F09 | The wind moved the leaves across the path. | The wind moved the leaves | Do not flag as figurative language. | Pass | Pass | No flags. |
| F10 | I have told you a million times to close the gate. | a million times | Flag only if hyperbole is within the stated tool scope; otherwise do not classify as a supported feature. | Pass | Pass | Scope check: hyperbole is outside the tool's defined scope and is not flagged. |
| C01 | The family decorated the house for Diwali. | Diwali | Flag as a possible cultural reference; invite teacher review. | Pass | Pass | Diwali flagged as name or cultural reference. |
| C02 | They shared idli and chutney at breakfast. | idli; chutney | Flag as possible cultural reference and/or borrowed vocabulary; allow overlapping notes. | Pass | Pass | idli and chutney flagged as rare or borrowed words (expected: cultural reference and/or borrowed vocabulary). |
| C03 | Priya walked to school with her brother. | Priya | Do not automatically label a character's name as a cultural reference. | Fail | Fail | Priya flagged as name or cultural reference. |
| C04 | The family visited the gurdwara on the holiday. | gurdwara | Flag as a possible cultural reference; invite teacher review. | Partial | Partial | gurdwara flagged only as rare or borrowed word, not as a cultural reference. |
| C05 | We ate rice for dinner before going outside. | rice | Do not automatically flag as a cultural reference. | Pass | Pass | rice not flagged. ate flagged as less common. |
| C06 | Asha wore a sari to the celebration. | sari | Flag as a possible cultural reference and/or borrowed vocabulary; invite teacher review. | Pass | Pass | sari flagged as rare or borrowed word. Asha also flagged as name or cultural reference. |
| C07 | The shopkeeper welcomed the visitors with the word Namaste. | Namaste | Flag as a possible cultural reference; invite teacher review. | Pass | Pass | Namaste flagged as name or cultural reference. shopkeeper and visitors also flagged. |
| C08 | The children travelled to Toronto for the school trip. | Toronto | Do not automatically label a proper place name as a cultural reference. | Fail | Fail | Toronto flagged as name or cultural reference. |
| C09 | During the celebration, the family lit diyas and shared sweets. | diyas | Flag as a possible cultural reference; invite teacher review. | Partial | Partial | diyas flagged only as rare or borrowed word, not as a cultural reference. |
| C10 | Grandpa explained how to make injera for the family meal. | injera | Flag as a possible borrowed-word/cultural-reference candidate, but leave relevance to teacher and learner context. | Pass | Pass | injera flagged as rare or borrowed word. Grandpa and meal also flagged. |
| S01 | Although it was raining, the children continued playing outside. | Although it was raining, the children continued playing outside. | Do not flag: one dependent clause and under 20 words. | Pass | Pass | Not flagged: 9 words and one subordinating word. Passes under the published definition (more than 20 words, or two or more subordinating words). |
| S02 | We stayed inside because the road was flooded after the storm. | We stayed inside because the road was flooded after the storm. | Do not flag: one dependent clause ("because") and under 20 words. | Fail | Fail | Flagged because "after" (a preposition here) is counted as a second subordinating word. |
| S03 | The dog slept beside the door. | The dog slept beside the door. | Do not flag as complex. | Pass | Pass | Not flagged as complex. |
| S04 | The girl who won the race smiled proudly at her family. | who won the race | Do not flag: one dependent clause and under 20 words. | Pass | Pass | Not flagged: one subordinating word (who). Passes under the published definition. |
| S05 | If the seeds receive enough water, they will grow into healthy plants. | If the seeds receive enough water, they will grow into healthy plants. | Do not flag: one dependent clause and under 20 words. | Pass | Pass | Not flagged: one subordinating word (if). Passes under the published definition. |
| S06 | The sun set, and the birds returned to their nests. | The sun set, and the birds returned to their nests. | Do not classify as complex solely because it contains and; it is compound. | Pass | Pass | Compound sentence not flagged. |
| S07 | When the bell rang, the students packed their books and left the classroom. | When the bell rang, the students packed their books and left the classroom. | Do not flag: one dependent clause and under 20 words. | Pass | Pass | Not flagged: one subordinating word (when). Passes under the published definition. |
| S08 | The boy laughed and waved to his friend. | The boy laughed and waved to his friend. | Do not flag as complex solely because it contains and; one clause with coordinated verbs. | Pass | Pass | Not flagged. |
| S09 | After the heavy rain stopped in the afternoon, the children from the nearby village walked carefully along the muddy path toward the river. | After the heavy rain stopped in the afternoon, the children from the nearby village walked carefully along the muddy path toward the river. | Flag under the adjustable length rule if it exceeds the configured word threshold. | Pass | Pass | Flagged as long sentence (over 20 words). |
| S10 | The teacher said that the experiment was complete before the students went home. | that the experiment was complete | Flag as a complex sentence. | Pass | Pass | Flagged: "that" and "before" counted as two subordinating words. |
