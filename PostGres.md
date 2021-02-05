# Postgres

## Fresh Install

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



## Revert to Earlier Version

1. Remove any existing versions

```bash
brew services stop postgresql 
brew services stop postgresql@13

brew uninstall postgresql 
brew uninstall postgresql@9.6

rm -rf /usr/local/var/postgres .psql_history .psqlrc .psql.local .pgpass .psqlrc.local
```
Brew services list should show no postgres

2. Install the Desired Version

```bash
brew install postgresql@12
brew services start postgresql@12
brew install postgresql
```
Brew services list should show just version 12 running


## Troubleshooting
* [Can't find the 'libpq-fe.h header when trying to install pg gem](https://stackoverflow.com/questions/6040583/cant-find-the-libpq-fe-h-header-when-trying-to-install-pg-gem)