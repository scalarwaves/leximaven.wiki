Leximaven consumes the [Rhymebrain.com](http://rhymebrain.com/api.html) JSON API to fetch rhymes, word info, and portmanteaus. ISO 639-1 [Language Codes](http://www.loc.gov/standards/iso639-2/php/English_list.php) are needed for Rhymebrain functions. Requests are limited to 350/hour.

The offensive word flag is **_not_** set for some words that are quite widely considered offensive (bitch, shit, etc.). This flag is colored **red**, the other two are white.

Leximaven command: **rbrain**

Leximaven subcommands:
- **combine** (combine/portmanteau)
- **info** (word info)
- **rhyme** (rhymes)
