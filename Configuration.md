Leximaven can get and set values in the configuration file once it's been initialized. Leximaven uses the [dotty](https://github.com/deoxxa/dotty) library to allow dot notation for nested values. See the [FAQ](https://github.com/drawnepicenter/leximaven/wiki/FAQ) for why I chose [noon](https://github.com/monsterkodi/noon) for the configuration file format.

Leximaven command: config

Leximaven subcommands:

- **init** - Creates configuration file in home directory (~/.leximaven.noon)
- **get** - Gets a value for a given key. Accepts dot notation for nested values.
- **set** - Sets a given key to a given value. Accepts dot notation for nested values.

#### Examples

For single values like `verbose` you can just do `leximaven config set verbose true`. For nested properties, use dot notation like so:

    $ leximaven config get wordsmith.lang
    Option wordsmith.lang is english.

    $ leximaven config set onelook.links true
    Set option onelook.links to true.

#### Saving flags

By default, the **merge** option is set to *true*, so CLI flags will be merged with the configuration from file. If you pass -s|--save with this, the config file will be overwritten with the current flags. If **merge** is set to *false*, the config file will always be used and --save won't work. To restore all defaults run `leximaven config init --force`.

#### Editing

Refer to the [noon](https://github.com/monsterkodi/noon) syntax guide. When editing the configuration file manually, please remember that empty strings are denoted by two pipes: || and 2 or more spaces separate keys from values.

#### API Rate Limiting

Rate limits are as follows:

- Datamuse - 100000/day
- Onelook - 10,000/day
- Rhymebrain - 350/hour
- Wordnik - 15,000/hour
- Wordsapi - 2500/day

For these services, Leximaven automatically handles these limits through the hardcoded **date** section of the config file. Timestamps are initialized during **config init**. In addition to notifying you of the remaining requests and each reset, an error will be thrown if:

- Attempting to set these values with **config set**
- Using a command when limit has been reached
