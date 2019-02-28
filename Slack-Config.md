**STATUS_CHANNEL** is the place to put notifications.

**REPORT_CHANNEL** is the place to put output file.

**LOG_CHANNEL** is the place to put command was executed.

**SLACK_BOT_TOKEN** is bot API or user API token that have permission to access channel above.

```
export LOG_CHANNEL=CGXXXXXX
export STATUS_CHANNEL=CGXXXXXX
export REPORT_CHANNEL=CGXXXXXX
export SLACK_BOT_TOKEN=xoxb-11
```


Add those line above to your `~/.bashrc` or `~/.zshrc` or whatever of yours and Osmedeus auto pickup these environment variables and add to config file or you have to edit manually in your `config.conf` file