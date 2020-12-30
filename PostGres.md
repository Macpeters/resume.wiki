# Postgres

Heroku doesn't support sqlite3, so we have to install pg instead, if we want to deploy to heroku

1. change the gemfile - replace sqlite3 with pg

2. Install postgres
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

## Now bundle should work
bundle
```

3. Update databases

database.yml should be updated - change adapter from sqlite3 to postgresql
```yml
adapter: postgresql
```
Change the name of each database to something custom such as
```yml
development:
  <<: *default
  database: my_database_development
```

4. Create and migrate the databases
```bash
rake db:create
rake db:migrate
be rake db:migrate
```

For more info [Installing Postgres Via Brew](https://gist.github.com/ibraheem4/ce5ccd3e4d7a65589ce84f2a3b7c23a3)