Adding new APIs to Leximaven is pretty straightforward. Look at the docs for [yargs](https://github.com/yargs/yargs) to understand the module format. Urban Dictionary has the simplest API, so it's a good example of how to implement a new module:

```javascript
const themes = require('../themes')
const tools = require('../tools')

const _ = require('lodash')
const chalk = require('chalk')
const needle = require('needle')
const noon = require('noon')

const CFILE = `${process.env.HOME}/.leximaven.noon`

exports.command = 'urban <query>'
exports.desc = 'Urban Dictionary definitions'
exports.builder = {
  out: {
    alias: 'o',
    desc: 'Write cson, json, noon, plist, yaml, xml',
    default: '',
    type: 'string',
  },
  force: {
    alias: 'f',
    desc: 'Force overwriting outfile',
    default: false,
    type: 'boolean',
  },
  save: {
    alias: 's',
    desc: 'Save flags to config file',
    default: false,
    type: 'boolean',
  },
  limit: {
    alias: 'l',
    desc: 'Limit number of results',
    default: 5,
    type: 'number',
  },
}
exports.handler = (argv) => {
  tools.checkConfig(CFILE)
  let config = noon.load(CFILE)
  const userConfig = {
    urban: {
      limit: argv.l,
    },
  }
  if (config.prefer) config = _.merge({}, config, userConfig)
  const theme = themes.loadTheme(config.theme)
  if (config.verbose) themes.labelDown('Urban Dictionary', theme, null)
  const words = argv._.slice(1)
  let query = ''
  if (words.length > 1) {
    query = words.join(' ')
  } else { query = words[0] }
  let url = `http://api.urbandictionary.com/v0/define?term=${query}`
  url = encodeURI(url)
  const tofile = { type: 'urban' }
  needle.get(url, (error, response) => {
    if (!error && response.statusCode === 200) {
      const limit = config.urban.limit
      const list = response.body.list.slice(0, limit)
      for (let i = 0; i <= list.length - 1; i++) {
        const result = list[i]
        themes.labelDown('Definition', theme, result.definition)
        tofile[[`definition${i}`]] = result.definition
      }
      if (argv.o) tools.outFile(argv.o, argv.f, tofile)
      if (argv.s) noon.save(CFILE, config)
    } else {
      console.error(`${chalk.red.bold(`HTTP ${response.statusCode}:`)} ${chalk.red(error)}`)
    }
  })
}
```

Each module registers a command with yargs. The command string defines the command and arguments. The builder object defines our options. The handler function contains our command logic.

After configuration checks and theme loading, we assemble the URL from the parsed arguments, `argv`. Needle fetches and parses the JSON response. For each piece of data that is printed in the console, the same data is added to the `tofile` object. If `--out` is specified, this object is passed to `tools.outFile` which is then encoded and saved. Finally, if `--save` is specified, options are saved to configuration.

As a more complete example, here is the Datamuse module:

```javascript
dmuse.js

exports.command = 'dmuse <command>'
exports.desc = 'Datamuse tasks'
exports.builder = (yargs) => yargs.commandDir('dmuse_cmds')
exports.handler = (argv) => {}
```

```javascript
dmuse_cmds/info.js

const themes = require('../../themes')
const tools = require('../../tools')

const _ = require('lodash')
const chalk = require('chalk')
const moment = require('moment')
const needle = require('needle')
const noon = require('noon')

const CFILE = `${process.env.HOME}/.leximaven.noon`

exports.command = 'get <condition>'
exports.desc = 'Datamuse query'
exports.builder = {
  out: {
    alias: 'o',
    desc: 'Write cson, json, noon, plist, yaml, xml',
    default: '',
    type: 'string',
  },
  force: {
    alias: 'f',
    desc: 'Force overwriting outfile',
    default: false,
    type: 'boolean',
  },
  save: {
    alias: 's',
    desc: 'Save flags to config file',
    default: false,
    type: 'boolean',
  },
  max: {
    alias: 'm',
    desc: 'Maximum number of results, 1 to 1000',
    default: 5,
    type: 'number',
  },
}
exports.handler = (argv) => {
  tools.checkConfig(CFILE)
  let config = noon.load(CFILE)
  let proceed = false
  const stamp = new Date(config.dmuse.date.stamp)
  const now = new Date
  const diff = moment(now).diff(stamp, 'hours')
  const reset = 24 - diff
  if (diff < 24) {
    config.dmuse.date.remain = config.dmuse.date.remain - 1
    noon.save(CFILE, config)
  } else if (diff >= 24) {
    config.dmuse.date.stamp = moment().format()
    config.dmuse.date.remain = config.dmuse.date.limit
    console.log(chalk.white(`Reset API limit to ${config.dmuse.date.limit}/${config.dmuse.date.interval}.`))
    config.dmuse.date.remain = config.dmuse.date.remain - 1
    noon.save(CFILE, config)
  }
  if (config.dmuse.date.remain === 0) {
    proceed = false
  } else if (config.dmuse.date.remain < 0) {
    proceed = false
    config.dmuse.date.remain = 0
    noon.save(CFILE, config)
  } else {
    proceed = true
  }
  if (proceed) {
    const userConfig = {
      dmuse: {
        max: argv.m,
      },
    }
    if (config.merge) config = _.merge({}, config, userConfig)
    const theme = themes.loadTheme(config.theme)
    if (config.verbose) themes.labelDown('Datamuse', theme, null)
    const ccont = []
    ccont.push(argv.condition)
    if (argv._.length > 1) {
      for (let i = 1; i <= argv._.length - 1; i++) {
        ccont.push(argv._[i])
      }
    }
    const prefix = 'http://api.datamuse.com/words?'
    let conditions = `max=${config.dmuse.max}&`
    _.each(ccont, (value) => {
      conditions = `${conditions}&${value}`
    })
    let url = `${prefix}${conditions}`
    url = encodeURI(url)
    const tags = {
      n: 'noun',
      adj: 'adjective',
      adv: 'adverb',
      syn: 'synonym',
    }
    const tofile = { type: 'datamuse', source: 'http://datamuse.com/api' }
    const ctstyle = _.get(chalk, theme.content.style)
    needle.get(url, (error, response) => {
      if (!error && response.statusCode === 200) {
        const resp = response.body
        for (let i = 0; i <= resp.length - 1; i++) {
          const item = resp[i]
          themes.labelRight('Match', theme, `${item.word} `)
          tofile[[`match${i}`]] = item.word
          if (item.tags !== undefined && item.tags !== []) {
            themes.labelRight('Tags', theme, null)
            for (let j = 0; j <= item.tags.length - 1; j++) {
              if (j === item.tags.length - 1) {
                process.stdout.write(ctstyle(`${tags[item.tags[j]]}`))
                tofile[[`tags${j}`]] = tags[item.tags[j]]
              } else {
                process.stdout.write(ctstyle(`${tags[item.tags[j]]}, `))
              }
            }
            console.log('')
          }
        }
        if (argv.o) tools.outFile(argv.o, argv.f, tofile)
        if (argv.s && config.merge) noon.save(CFILE, config)
        if (argv.s && !config.merge) console.err(chalk.red('Set option merge to true!'))
        console.log(`${config.dmuse.date.remain}/${config.dmuse.date.limit} requests remaining today, will reset in ${reset} hours.`)
      } else {
        console.error(`${chalk.red.bold(`HTTP ${response.statusCode}:`)} ${chalk.red(error)}`)
      }
    })
  } else {
    console.error(chalk.red(`Reached today's usage limit of ${config.dmuse.date.limit}.`))
    process.exit(1)
  }
}
```

```javascript
dmuse_cmds/info.js

const tools = require('../../tools')

const chalk = require('chalk')
const moment = require('moment')
const needle = require('needle')
const noon = require('noon')

const CFILE = `${process.env.HOME}/.leximaven.noon`

exports.command = 'info'
exports.desc = 'Datamuse metrics'
exports.builder = {}
exports.handler = (argv) => {
  tools.checkConfig(CFILE)
  const config = noon.load(CFILE)
  const url = 'http://api.datamuse.com/metrics'
  needle.get(url, (error, response) => {
    if (!error && response.statusCode === 200) {
      const body = response.body
      const version = body[0]
      const qps = body[1]
      const sugf = body[2]
      const sugn = body[3]
      const wordf = body[4]
      const wordn = body[5]
      console.log(chalk.white(`Current queries per second (v${Math.round(version.value * 100) / 100.0}): ${Math.round(qps.value * 100) / 100.0}`))
      console.log(chalk.white(`Latency (/words): ${Math.round(wordf.value * 100000) / 100.0} ms (median), ${Math.round(wordn.value * 100000) / 100.0} ms (99 %ile)`))
      console.log(chalk.white(`Latency (/sug): ${Math.round(sugf.value * 100000) / 100.0} ms (median), ${Math.round(sugn.value * 100000) / 100.0} ms (99 %ile)`))
    } else {
      console.error(`${chalk.red.bold(`HTTP ${response.statusCode}:`)} ${chalk.red(error)}`)
    }
  })
  const limit = config.dmuse.date.limit
  const remain = config.dmuse.date.remain
  const stamp = new Date(config.dmuse.date.stamp)
  const reset = 24 - moment(new Date).diff(stamp, 'hours')
  console.log(chalk.white(`${remain}/${limit} requests remain today, will reset in ${reset} hours.`))
}
```

**dmuse.js** sets our subdirectory and loads each module in this folder as a subcommand of **dmuse**.

**get.js** is the API query command. After the config is loaded, the timestamp is checked for rate limiting. If the limit hasn't been reached, the proceed check runs the command logic.

**info.js** displays Datamuse metrics and API usage.
