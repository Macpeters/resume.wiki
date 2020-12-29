Postgres

Heroku doesn't support sqlite3, so we have to install pg instead, if we want to deploy to heroku

1. change the gemfile - replace sqlite3 with pg

```bash
brew doctor
brew update
brew install postgres

ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents

## create aliases
alias pg_start="launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist"
alias pg_stop="launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist"

## start postgres
pg_start
createdb `whoami`
## test postgres - should return a version
psql
```