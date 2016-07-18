Datamuse powers Onelook. It defines a query syntax for conditions which are described below. Follow URL parameter syntax (ml=word+or+phrase&) and join multi-word conditions with+plus+signs. See [Datamuse](http://www.datamuse.com/api/) for detailed API info. Requests are limited to 100,000/day.

Leximaven command: **dmuse**

Leximaven subcommands:
- **get** Datamuse query
- **info** Datamuse metrics and API usage


#### Hard Constraints

**ml - Means like** constraint: require that the results have a meaning related to this string value, which can be any word or sequence of words. (This is effectively the [reverse dictionary](http://onelook.com/reverse-dictionary.shtml) feature of OneLook.)

**sl - Sounds like** constraint: require that the results are pronounced similarly to this string of characters. (If the string of characters doesn't have a known pronunciation, the system will make its best guess using a text-to-phonemes algorithm.)

**sp - Spelled like** constraint: require that the results are spelled similarly to this string of characters, or that they match this [wildcard](http://www.onelook.com/?c=faq#patterns) pattern. A pattern can include any combination of alphanumeric characters, spaces, and two reserved characters that represent placeholders — **\*** (which matches any number of characters) and **?** (which matches exactly one character).

**rel_[code] - Related words** constraints: require that each of the resulting words, when paired with the word in this parameter, are in a predefined lexical relation indicated by [code]. Any number of these parameters may be specified any number of times. An assortment of semantic, phonetic, and corpus-statistics-based relations are available.

[code] is a three-letter identifier from the list below.

[code] | Description | Example
--- | --- | ---
jja	| Popular nouns modified by the given adjective, per Google Books Ngrams | gradual → increase
jjb	| Popular adjectives used to modify the given noun, per Google Books Ngrams | beach → sandy
syn	| Synonyms (words contained within the same WordNet synset)	| ocean → sea
ant	| Antonyms (per WordNet) | late → early
spc	| "Kind of" (direct hypernyms, per WordNet) | gondola → boat
gen	| "More general than" (direct hyponyms, per WordNet) | boat → gondola
com | "Comprises" (direct holonyms, per WordNet) | car → accelerator
par	| "Part of" (direct meronyms, per WordNet) | trunk → tree
bga	| Frequent followers (w' such that P(w':w) ≥ 0.001, per Google Books Ngrams) | wreak → havoc
bgb	| Frequent predecessors (w′ such that P(w:w′) ≥ 0.001, per Google Books Ngrams) | havoc → wreak
rhy	| Rhymes ("perfect" rhymes, per RhymeZone) | spade → aid
nry	| Approximate rhymes (per RhymeZone) | forest → chorus
hom	| Homophones (sound-alike words) | course → coarse
cns	| Consonant match | sample → simple

#### Contextual hints

**topics - Topic words:** An optional hint to the system about the theme of the document being written. Results will be skewed toward these topics. At most 5 words can be specified. Space or comma delimited. Nouns work best.

**lc - Left context:** An optional hint to the system about the word that appears immediately to the left of the target word in a sentence. (At this time, only a single word may be specified.)

**rc - Right context:** An optional hint to the system about the word that appears immediately to the right of the target word in a sentence. (At this time, only a single word may be specified.)

In the above table, the first four parameters (**ml, sl, sp, rel_[code]**) can be thought of as hard constraints on the result set, while the next three (**topic, lc, and rc**) can be thought of as context hints. The latter only impact the order in which results are returned. All parameters are optional.
