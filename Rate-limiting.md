### Rate limiting

Rate limits are as follows:

- Datamuse - 100,000/day
- Onelook - 10,000/day
- Rhymebrain - 350/hour
- Wordnik - 15,000/hour

For these services, Leximaven automatically handles these limits through the hardcoded **date** section of the config file. Timestamps are initialized during **config init**. In addition to notifying you of the remaining requests and each reset, an error will be thrown if:

- Attempting to set these values with **config set**
- Using a command when limit has been reached

You can turn off the per-command countdown of remaining requests by setting the **usage** option to *false*.

Please read and follow the terms of service for these APIs, they are so awesome and useful and we're all really lucky to have them. The rates for free access are generous. For those services that don't have specific rate limits respect and preserve them for all to share.
