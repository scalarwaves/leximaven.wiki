# leximaven

leximaven is a command line tool for fetching information about words. It pretty prints the results in the terminal, and it can also export the results to [CSON](https://github.com/bevry/cson), JSON, [noon](https://github.com/monsterkodi/noon), Plist, XML, and YAML.

## Table of Contents

-   [Project Status](https://github.com/drawnepicenter/leximaven/blob/master/README.md#leximaven)
-   [Introduction](https://github.com/drawnepicenter/leximaven/blob/master/README.md#introduction)
-   [Platform](https://github.com/drawnepicenter/leximaven/blob/master/README.md#platform)
-   [Installation](https://github.com/drawnepicenter/leximaven/blob/master/README.md#installation)
    -   [Linux installation](https://github.com/drawnepicenter/leximaven/blob/master/README.md#linux-installation)
    -   [Windows installation](https://github.com/drawnepicenter/leximaven/blob/master/README.md#windows-installation)
-   [Usage](https://github.com/drawnepicenter/leximaven/blob/master/README.md#usage)
-   [Resources](https://github.com/drawnepicenter/leximaven/blob/master/README.md#resources)
-   [Contributing](https://github.com/drawnepicenter/leximaven/blob/master/CONTRIBUTING.md)
-   [Gratitude](https://github.com/drawnepicenter/leximaven/blob/master/README.md#graditude)
-   [Extras](https://github.com/drawnepicenter/leximaven/blob/master/README.md#extras)
-   [Acronyms](#acronyms)
-   [Anagrams](#anagrams)
-   [Completion](#completion)
    -   [Bash instructions](#bash-instructions)
    -   [Zsh instructions](#zsh-instructions)
-   [Configuration](#configuration)
    -   [Examples](#examples)
    -   [Saving flags](#saving-flags)
    -   [Editing](#editing)
-   [Datamuse](#datamuse)
    -   [Hard Constraints](#hard-constraints)
    -   [Contextual hints](#contextual-hints)
-   [Defaults](#defaults)
-   [Engine](#engine)
-   [Frequently (or Never) Asked Questions](#frequently-or-never-asked-questions)
    -   [What is leximaven?](#what-is-leximaven)
    -   [What is Lyracyst?](#what-is-lyracyst)
    -   [What is noon?](#what-is-noon)
    -   [Why Node.js?](#why-nodejs)
    -   [Why ES6(2015)?](#why-es62015)
    -   [Why create a tool like this?](#why-create-a-tool-like-this)
-   [Features](#features)
-   [New APIs](#new-apis)
-   [Onelook](#onelook)
-   [Rate limiting](#rate-limiting)
-   [Rhymebrain](#rhymebrain)
-   [Themes](#themes)
-   [Urban Dictionary](#urban-dictionary)
-   [Wordmap](#wordmap)
-   [Wordnik](#wordnik)

## Acronyms

leximaven command: **acronym**, **acro**, **ac**

[Silmaril's Acronym Server](http://acronyms.silmaril.ie/#about) began as an email service in 1987. Since then it has helped people know acronyms in one form or another. See their [documentation](http://acronyms.silmaril.ie/#api) for the XML API.

## Anagrams

leximaven command: **anagram**, **an**

NOTE: Anagrams are currently disabled. See the CHANGELOG for more information.

Wordsmith's [anagram generator](http://www.wordsmith.org/anagram/advanced.html) is one of the best. It's been around forever and it is rock solid. Here's Wordsmith's own [tips for finding great anagrams](http://wordsmith.org/anagram/tips.html), and [practical uses of anagrams](http://wordsmith.org/anagram/practical.html).

## Completion

leximaven command: **completion**, **comp**

### Bash instructions

Run `leximaven comp >> ~/.bashrc`, then `source ~/.bashrc` to enable shell completion for leximaven commands and options.

### Zsh instructions

To Zsh read your bash script, add to `~/.zshrc`:
`autoload bashcompinit`
`bashcompinit`

Now run `leximaven comp >> ~/.zshrc` and `source ~/.zshrc`.

## Configuration

leximaven command: **configuration**, **config**, **conf**

leximaven subcommands:

-   **init** - Creates configuration file in home directory (~/.leximaven.noon)
-   **get** - Gets a value for a given key. Accepts dot notation for nested values.
-   **set** - Sets a given key to a given value. Accepts dot notation for nested values.

leximaven can get and set values in the configuration file once it's been initialized. leximaven uses the [dot-prop](https://github.com/sindresorhus/dot-prop) library to allow dot notation for nested values. See the [FAQ](#frequently-or-never-asked-questions) for why I chose [noon](https://github.com/monsterkodi/noon) for the configuration file format.

### Examples

For single values like `verbose` you can just do `leximaven config set verbose true`. For nested properties, use dot notation like so:

```
$ leximaven config get wordsmith.lang
Option wordsmith.lang is english.

$ leximaven config set onelook.links true
Set option onelook.links to true.
```

### Saving flags

By default, the **merge** option is set to _true_, so CLI flags will be merged with the configuration from file. If you pass -s|--save with this, the config file will be overwritten with the current flags. If **merge** is set to _false_, the config file will always be used and --save won't work. To restore all defaults run `leximaven config init --force`.

### Editing

Refer to the [noon](https://github.com/monsterkodi/noon) syntax guide. When editing the configuration file manually, please remember that empty strings are denoted by two pipes: || and 2 or more spaces separate keys from values.

## Datamuse

leximaven command: **datamuse**, **dmuse**, **dm**

leximaven subcommands:

-   **get** Datamuse query
-   **info** Datamuse metrics and API usage

Datamuse powers Onelook. It defines a query syntax for conditions which are described below. Follow URL parameter syntax (ml=word+or+phrase&) and join multi-word conditions with+plus+signs. See [Datamuse](http://www.datamuse.com/api/) for detailed API info. Requests are limited to 100,000/day.

### Hard Constraints

**ml - Means like** constraint: require that the results have a meaning related to this string value, which can be any word or sequence of words. (This is effectively the [reverse dictionary](http://onelook.com/reverse-dictionary.shtml) feature of OneLook.)

**sl - Sounds like** constraint: require that the results are pronounced similarly to this string of characters. (If the string of characters doesn't have a known pronunciation, the system will make its best guess using a text-to-phonemes algorithm.)

**sp - Spelled like** constraint: require that the results are spelled similarly to this string of characters, or that they match this [wildcard](http://www.onelook.com/?c=faq#patterns) pattern. A pattern can include any combination of alphanumeric characters, spaces, and two reserved characters that represent placeholders — **\*** (which matches any number of characters) and **?** (which matches exactly one character).

**rel\_[code] - Related words** constraints: require that each of the resulting words, when paired with the word in this parameter, are in a predefined lexical relation indicated by [code]. Any number of these parameters may be specified any number of times. An assortment of semantic, phonetic, and corpus-statistics-based relations are available.

[code] is a three-letter identifier from the list below.

| [code] | Description                                                                   | Example            |
| ------ | ----------------------------------------------------------------------------- | ------------------ |
| jja    | Popular nouns modified by the given adjective, per Google Books Ngrams        | gradual → increase |
| jjb    | Popular adjectives used to modify the given noun, per Google Books Ngrams     | beach → sandy      |
| syn    | Synonyms (words contained within the same WordNet synset)                     | ocean → sea        |
| ant    | Antonyms (per WordNet)                                                        | late → early       |
| spc    | "Kind of" (direct hypernyms, per WordNet)                                     | gondola → boat     |
| gen    | "More general than" (direct hyponyms, per WordNet)                            | boat → gondola     |
| com    | "Comprises" (direct holonyms, per WordNet)                                    | car → accelerator  |
| par    | "Part of" (direct meronyms, per WordNet)                                      | trunk → tree       |
| bga    | Frequent followers (w' such that P(w':w) ≥ 0.001, per Google Books Ngrams)    | wreak → havoc      |
| bgb    | Frequent predecessors (w′ such that P(w:w′) ≥ 0.001, per Google Books Ngrams) | havoc → wreak      |
| rhy    | Rhymes ("perfect" rhymes, per RhymeZone)                                      | spade → aid        |
| nry    | Approximate rhymes (per RhymeZone)                                            | forest → chorus    |
| hom    | Homophones (sound-alike words)                                                | course → coarse    |
| cns    | Consonant match                                                               | sample → simple    |

### Contextual hints

**topics - Topic words:** An optional hint to the system about the theme of the document being written. Results will be skewed toward these topics. At most 5 words can be specified. Space or comma delimited. Nouns work best.

**lc - Left context:** An optional hint to the system about the word that appears immediately to the left of the target word in a sentence. (At this time, only a single word may be specified.)

**rc - Right context:** An optional hint to the system about the word that appears immediately to the right of the target word in a sentence. (At this time, only a single word may be specified.)

In the above table, the first four parameters (**ml, sl, sp, rel\_[code]**) can be thought of as hard constraints on the result set, while the next three (**topic, lc, and rc**) can be thought of as context hints. The latter only impact the order in which results are returned. All parameters are optional.

## Defaults

-   The flags and their short forms are carefully chosen to avoid conflicts with _that specific command's other flags_. Another command may use different short forms for disambiguation. For example, most commands use the short form -l/m for --limit/max. Now compare the anagram command, which has **four** long options that start with 'l', and **three** that start with 'm'.
-   The three options that are considered 'global' and are always the same are --force (-f), --out (-o), and --save (-s). Output format is determined automatically by the extension of the outfile.
-   leximaven tries to have sensible defaults so that you can get interesting results without having to use flags. Most of the time you can just run the command with a query.
-   Using the -h/--help flag with a command will also list default values for each flag.
-   Mostly CLI defaults are based on the API's defaults. In a few cases (like the WLMI option for Wordnik's bi-gram phrases) I based the default on my experimentation with the API.
-   The **date** section of Datamuse, Onelook, Rhymebrain, and Wordnik is hardcoded defaults used for rate-limiting.
-   Find what works for you and use the configuration system to override the built-in defaults.

## Engine

-   [chalk](https://github.com/chalk/chalk), [ora](https://github.com/sindresorhus/ora), and [yargonaut](https://github.com/nexdrew/yargonaut) are used to style the terminal output.
-   [date-fns](https://github.com/date-fns/date-fns) manipulates timestamps for rate limiting.
-   [good-guy-http](https://github.com/Schibsted-Tech-Polska/good-guy-http) gets and caches HTTP requests.
-   [yargs](https://github.com/yargs/yargs) is used for creating the CLI.
-   [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) is used for XML format, and [noon](https://github.com/monsterkodi/noon) is used for all other formats.
-   [x-ray](https://github.com/lapwinglabs/x-ray) scrapes sites without an exposed JSON or XML API.

## Frequently (or Never) Asked Questions

### What is leximaven?

leximaven is a command-line tool that fetches information about words and pretty-prints the results in your terminal. It is based on Lyracyst which I released under my other pseudonym [weirdpercent](https://github.com/weirdpercent).

### What is Lyracyst?

[Lyracyst](https://github.com/weirdpercent/lyracyst) is a similar tool written in Ruby and is no longer maintained. I've wanted a Javascript version for awhile, and leximaven is the result. It has features never before seen in Lyracyst and is generally more robust.

### What is noon?

[noon](https://github.com/monsterkodi/noon), or 'nother ordinary object notation, is a human-readable data format created by [monsterkodi](https://github.com/monsterkodi). Despite noon being very new, I decided to use it for leximaven's configuration file because it is incredibly terse, even more so than [hjson](http://hjson.org) and [cson](https://github.com/bevry/cson). This is me supporting a young project that I would like to see get wider recognition. It also makes it dead simple to load and save cson, json, plist, and yaml.

### Why Node.js?

I've been wanting to learn Javascript and Node for a long time, and porting a codebase I know very well seemed a good way to do that. Though Ruby is cross-platform, I don't like the headache of trying to support multiple implementations (1.8 vs 1.9, JRuby, Rubinius, Macruby, etc). Node just seems to do cross-platform better. It also makes building some kind of web interface in the future infinitely easier.

### Why ES6(2015)?

Because you can take the [parts](https://github.com/lukehoban/es6features) you like and leave the rest. Tools like Babel make it really easy to do this.

### Why create a tool like this?

I am a leximaven, a lover of words. I do a lot of writing and I wanted a tool for constructing prose that **rocks**.

## Features

-   [Extensible](#new-apis)
-   [Maps of word info](#wordmap)
-   Configuration file in your home directory called `.leximaven.noon`
-   Access configuration settings by passing commands, setting flags, or just editing the configuration file manually
-   Sensible command line defaults and aliases
-   XML parsing and building with [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js)
-   In-memory caching and other neat features handled by [good-guy-http](https://github.com/Schibsted-Tech-Polska/good-guy-http), which is based on [request](https://github.com/request/request)
-   Scrape websites with [x-ray](https://github.com/lapwinglabs/x-ray)
-   Save data to [CSON](https://github.com/bevry/cson), JSON, [noon](https://github.com/monsterkodi/noon), Plist, XML, and YAML
-   Acronyms and Dewey Decimal Classification codes from [Acronym Server](http://acronyms.silmaril.ie)
-   Many kinds of related words based on constraints from [Datamuse](http://www.datamuse.com/api/)
-   Definitions, phrases, related words, and resource links from [Onelook](http://www.onelook.com)
-   Rhymes, word info, and portmanteaus from [Rhymebrain](http://rhymebrain.com)
-   Definitions from [Urban Dictionary](http://www.urbandictionary.com)
-   Definitions, examples, related words, pronunciations, hyphenation, phrases, and etymologies from [Wordnik](http://www.wordnik.com)
-   Anagrams from [Wordsmith](http://www.wordsmith.org/anagram/advanced.html)
-   Automatic rate-limiting for Datamuse, Onelook, Rhymebrain, and Wordnik

## New APIs

Adding new APIs to leximaven is pretty straightforward. Look at the docs for [yargs](https://github.com/yargs/yargs) to understand the module format. Urban Dictionary has the simplest API, so it's a good example of how to implement a new module.

-   [urban.js](https://github.com/drawnepicenter/leximaven/blob/master/src/commands/urban.js)

Each module registers a command with yargs. The command string defines the command and arguments. The builder object defines our options. The handler function contains our command logic.

After configuration checks and theme loading, we assemble the URL from the parsed arguments, `argv`. `good-guy-http` fetches the JSON response. For each piece of data that is printed in the console, the same data is added to the `tofile` object. If `--out` is specified, this object is passed to `tools.outFile` which is then encoded and saved. Finally, if `--save` is specified, options are saved to configuration.

As a more complete example, here is the Datamuse module:

-   [datamuse.js](https://github.com/drawnepicenter/leximaven/blob/master/src/commands/datamuse.js)
-   [datamuse/get.js](https://github.com/drawnepicenter/leximaven/blob/master/src/commands/datamuse/get.js)
-   [datamuse/info.js](https://github.com/drawnepicenter/leximaven/blob/master/src/commands/datamuse/info.js)

**datamuse.js** sets our subdirectory and loads each module in this folder as a subcommand of **datamuse**.

**get.js** is the API query command. After the config is loaded, the timestamp is checked for rate limiting. If the limit hasn't been reached, the proceed check runs the command logic.

**info.js** displays Datamuse metrics and API usage.

## Onelook

leximaven command: **onelook**, **one**, **ol**

[Onelook](http://www.onelook.com/?c=faq) offers an XML API for basic search features. Onelook is good for definitions and quick searches, use [Datamuse](#datamuse) (which powers Onelook) when you need more control. Requests are limited to 10,000/day.

leximaven fetches definitions, phrases, related words, and optionally resource links (verbose).

### Rate limiting

Rate limits are as follows:

-   Datamuse - 100,000/day
-   Onelook - 10,000/day
-   Rhymebrain - 350/hour
-   Wordnik - 15,000/hour

For these services, leximaven automatically handles these limits through the hardcoded **date** section of the config file. Timestamps are initialized during **config init**. In addition to notifying you of the remaining requests and each reset, an error will be thrown if:

-   Attempting to set these values with **config set**
-   Using a command when limit has been reached

You can turn off the per-command countdown of remaining requests by setting the **usage** option to _false_.

Please read and follow the terms of service for these APIs, they are so awesome and useful and we're all really lucky to have them. The rates for free access are generous. For those services that don't have specific rate limits respect and preserve them for all to share.

## Rhymebrain

leximaven command: **rhymebrain**, **rbrain**, **rb**

leximaven subcommands:

-   **combine**, **comb**, **portmanteau** (combine/portmanteau)
-   **info** (word info)
-   **rhyme**, **rh** (rhymes)

leximaven consumes the [Rhymebrain.com](http://rhymebrain.com/api.html) JSON API to fetch rhymes, word info, and portmanteaus. ISO 639-1 [Language Codes](http://www.loc.gov/standards/iso639-2/php/English_list.php) are needed for Rhymebrain functions. Requests are limited to 350/hour.

The offensive word flag is **_not_** set for some words that are quite widely considered offensive (bitch, shit, etc.). This flag is colored **red**, the other two are white.

## Themes

leximaven command: **list**, **ls**, **themes**

leximaven has a theme system that is accessible through the configuration file setting `theme` and the `themes` directory. Theme files are in [noon](https://github.com/mosterkodi/noon) format and use dot notation to store the [chalk](https://github.com/chalk/chalk) styles.

When printing data to the console, themes follow this order: `prefix->label->suffix->connector->content`. The label function also takes a direction, 'right' or 'down'. 'Right' prints everything on one line, whereas 'down' prints the connector and content on the line below.

## Urban Dictionary

leximaven command: **urban**, **urb**, **slang**

leximaven consumes [Urban Dictionary](http://www.urbandictionary.com)'s unofficial JSON API to provide slang and colloquialisms. Because it's an _urban_ dictionary it should go without saying, but this site is frequently vulgar.

## Wordmap

leximaven command: **wordmap**, **map**, **wm**

Printing the output of each leximaven command in succession is a feature I call wordmaps. The command `leximaven wordmap ubiquity` will get acronyms, anagrams, definitions, etymologies, examples, hyphenation, info, portmanteaus, pronunciations, related words, rhymes, and urban definitions for the word "ubiquity" all at once. For simplicity's sake, the wordmap command does not serialize the data to file. If you want your results serialized, make a simple shell script like the following:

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
leximaven rhymebrain combine -o noon/combine.noon $1
leximaven rhymebrain info -o noon/info.noon $1
leximaven rhymebrain rhyme -o noon/rhyme.noon $1
leximaven acronym -o noon/acronym.noon $1
leximaven anagram -o noon/anagram.noon $1
leximaven datamuse -o noon/dmuse.noon ml=$1
leximaven onelook -o noon/look.noon $1
leximaven urban -o noon/urban.noon $1
```

Then run it like this: `sh noon.sh ubiquity`

## Wordnik

leximaven command: **wordnik**, **wnik**, **wn**

leximaven subcommands:

-   **define**, **def** (definitions)
-   **example**, **ex** (examples)
-   **hyphen**, **hyphenate**, **hy** (hyphenation)
-   **origin**, **or**, **etymology** (origin/etymology)
-   **phrase**, **ph**, **ngram** (phrases)
-   **pronounce**, **pr** (pronunciations)
-   **relate**, **related**, **rel** (related words)

Please refer to CLI documentation or Wordnik's [developer docs](http://developer.wordnik.com/docs.html) for details. Wordnik is used to fetch definitions, examples, related words, pronunciations, hyphenation, phrases, and etymologies. These commands will not work without an API key in environment variable WORDNIK. Requests are limited to 15,000/hour.
