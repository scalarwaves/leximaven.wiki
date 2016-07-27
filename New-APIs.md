Adding new APIs to Leximaven is pretty straightforward. Look at the docs for [yargs](https://github.com/yargs/yargs) to understand the module format. Urban Dictionary has the simplest API, so it's a good example of how to implement a new module.

- [urban.js](https://github.com/drawnepicenter/leximaven/blob/master/src/cmds/urban.js)

Each module registers a command with yargs. The command string defines the command and arguments. The builder object defines our options. The handler function contains our command logic.

After configuration checks and theme loading, we assemble the URL from the parsed arguments, `argv`. Needle fetches and parses the JSON response. For each piece of data that is printed in the console, the same data is added to the `tofile` object. If `--out` is specified, this object is passed to `tools.outFile` which is then encoded and saved. Finally, if `--save` is specified, options are saved to configuration.

As a more complete example, here is the Datamuse module:

- [dmuse.js](https://github.com/drawnepicenter/leximaven/blob/master/src/cmds/dmuse.js)
- [dmuse_cmds/get.js](https://github.com/drawnepicenter/leximaven/blob/master/src/cmds/dmuse_cmds/get.js)
- [dmuse_cmds/info.js](https://github.com/drawnepicenter/leximaven/blob/master/src/cmds/dmuse_cmds/info.js)

**dmuse.js** sets our subdirectory and loads each module in this folder as a subcommand of **dmuse**.

**get.js** is the API query command. After the config is loaded, the timestamp is checked for rate limiting. If the limit hasn't been reached, the proceed check runs the command logic.

**info.js** displays Datamuse metrics and API usage.
