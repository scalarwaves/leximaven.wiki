### Defaults

- The flags and their short forms are carefully chosen to avoid conflicts with *that specific command's other flags*. Another command may use different short forms for disambiguation. For example, most commands use the short form -l/m for --limit/max. Now compare the anagram command, which has **four** long options that start with 'l', and **three** that start with 'm'.
- The three options that are considered 'global' and are always the same are --force (-f), --outfile (-o), and --save (-s). Output format is determined automatically by the extension of the outfile.
- The **prefer** option is set to true, so Leximaven will merge the command config with the current config. Using --save then actually writes the new config object to the config file. Without prefer set to true, --save won't work.
- Leximaven tries to have sensible defaults so that you can get interesting results without having to use flags. Most of the time you can just run the command with a query.
- Using the -h/--help flag with a command will also list default values for each flag.
- Mostly CLI defaults are based on the API's defaults. In a few cases (like the WLMI option for Wordnik's bi-gram phrases) I based the default on my experimentation with the API.
- Find what works for you and use the configuration system to override the built-in defaults.
