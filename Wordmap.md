### Wordmaps

Printing the output of each Leximaven command in succession is a feature I call wordmaps. The command `leximaven map ubiquity` will get acronyms, anagrams, definitions, etymologies, examples, hyphenation, info, portmanteaus, pronunciations, related words, rhymes, and urban definitions for the word "ubiquity" all at once. For simplicity's sake, the map command does not serialize the data to file. If you want your results serialized, make a simple shell script like the following:

```shell
#!/bin/bash
mkdir -p noon
leximaven wordnik define -o noon/define.noon $1
leximaven wordnik example -o noon/example.noon $1
leximaven wordnik hyphen -o noon/hyphen.noon $1
leximaven wordnik origin -o noon/origin.noon $1
leximaven wordnik phrase -o noon/phrase.noon $1
leximaven wordnik pronounce -o noon/pronounce.noon $1
leximaven wordnik relate -o noon/relate.noon $1
leximaven rbrain combine -o noon/combine.noon $1
leximaven rbrain info -o noon/info.noon $1
leximaven rbrain rhyme -o noon/rhyme.noon $1
leximaven acronym -o noon/acronym.noon $1
leximaven anagram -o noon/anagram.noon $1
leximaven dmuse -o noon/dmuse.noon ml=$1
leximaven onelook -o noon/look.noon $1
leximaven urban -o noon/urban.noon $1
```

Then run it like this: `sh noon.sh ubiquity`
