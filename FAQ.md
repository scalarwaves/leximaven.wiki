## Frequently (or Never) Asked Questions

### What is Leximaven?

Leximaven is a command-line tool that fetches information about words and pretty-prints the results in your terminal. It is based on Lyracyst which I released under my other pseudonym [weirdpercent](https://github.com/weirdpercent).

### What is Lyracyst?

[Lyracyst](https://github.com/weirdpercent/lyracyst) is a similar tool written in Ruby and is no longer maintained. I've wanted a Javascript version for awhile, and Leximaven is the result. It has features never before seen in Lyracyst and is generally more robust.

### What is noon?

[noon](https://github.com/monsterkodi/noon), or 'nother ordinary object notation, is a human-readable data format created by [monsterkodi](https://github.com/monsterkodi). Despite noon being very new, I decided to use it for Leximaven's configuration file because it is incredibly terse, even more so than [hjson](http://hjson.org) and [cson](https://github.com/bevry/cson). This is me supporting a young project that I would like to see get wider recognition. It also makes it dead simple to load and save cson, json, plist, and yaml.

### Why Node.js?

I've been wanting to learn Javascript and Node for a long time, and porting a codebase I know very well seemed a good way to do that. Though Ruby is cross-platform, I don't like the headache of trying to support multiple implementations (1.8 vs 1.9, JRuby, Rubinius, Macruby, etc). Node just seems to do cross-platform better. It also makes building some kind of web interface in the future infinitely easier.

### Why ES6(2015)?

Because you can take the [parts](https://github.com/lukehoban/es6features) you like and leave the rest. Tools like Babel make it really easy to do this.

### Why create a tool like this?

I am a leximaven, a lover of words. I do a lot of writing and I wanted a tool for constructing prose that **rocks**.
