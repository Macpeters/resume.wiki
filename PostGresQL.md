[PostgreSQL](https://www.postgresql.org/) is a powerful, open source object-relational database system.

## Installing

```bash
# Update homebrew
brew update
brew tap homebrew/services

# Install PostgreSQL specific version
brew install postgresql@11
brew services start postgresql@11
```

Update your `.zshrc` file's bin path.
```
if [ -d "/usr/local/opt/postgresql@11/bin" ] ; then
  export PATH="/usr/local/opt/postgresql@11/bin:$PATH"
fi
```

*NOTE - PostgreSQL does not have a default `root` user. Instead it uses roles and associates your current user login with the `postgres` role. To connect to postgres use your current user name (i.e. `whoami`)*

```bash
# load interactive shell
psql postgres

\q # to quit
```

## Command Line

Here is a list of common postgres command line tools:

```bash
psql # sql commands
dropdb # drops a database
createdb # creates a database
pg_dump # for database backups
pg_restore # for database restores
```

The [dotfiles project](https://github.com/InfoTech/dotfiles/blob/master/plugins/postgres/postgres.plugin.zsh) contains a helper script to restore database dumps locally.
Example:
```bash
pg_restore_db -f [path/to/dump] -d [target_db_name]
```
You will have to import each database separately.  You can get the backup .dump files from the AWSBackupsDevs folder 
```bash
pg_restore_db -f /Users/username/Desktop/kestrel.dump -d kestrel_development
pg_restore_db -f /Users/username/Desktop/kestrel_warehouse.dump -d kestrel_warehouse_development
```


### Applications

Install some recommended client applications:

```bash
# Similar to Sequel Pro
brew cask install postico --force

# Official PostgreSQL Admin GUI
brew cask install pgadmin4 --force
```

### Extensions

PostgreSQL has extension support to add extended features (i.e. crosstab). These extensions must be explicitly enabled on the database server by a super user role. Connect to the database server as the super user (i.e. $USER or 'rails' in AWS)

```bash
# Enable table functions on all new databases (i.e. crosstab)
psql -d template1 -c 'CREATE EXTENSION tablefunc;'

# Enable table functions on a specific database
psql -d [database] -c 'CREATE EXTENSION tablefunc;'
```

## Troubleshooting

### Reinstall/Upgrade/Start Postgres

#### Checks and Updates
```bash
brew update
brew doctor
```
```bash
only one postgres should be listed - and started
brew services list
```

check all versions installed with homebrew
```bash
brew list --versions | grep postgres
```
the correct version of postgres has a checkmark (currently 11)
```bash
brew search postgresql
```
Check the current version:
```bash
psql --version
```

Check the version of pg_upgrade to make sure it matches
```bash
pg_upgrade --version
```

Uninstall Unwanted Versions
```bash
brew uninstall postgresql@9.6 
rm -R /usr/local/var/postgres
```

#### Now the Install
```bash
brew install postgresql@11
brew link postgresql@11 --force
brew services start postgresql@11
brew postinstall postgresql@11
```

### Errors

#### Installing postgresql

FATAL role: “username” doesn’t exist
```bash
createuser -u postgres
```

FATAL role: “Postgres” doesn’t exist
```bash
reinstall postgres (see above)
```

initdb: error: directory "/usr/local/var/postgres" exists but is not empty
```bash
rm -R /usr/local/var/postgres
brew postinstall postgresql
brew services start postgresql
```

—————
#### Running pg_restore

_“AS Integer’_
This was introduced in PSQL@10 - upgrade postgres to get rid of it

_pg_restore: from TOC entry 1415; 1259 146082050 SEQUENCE dim_sr_offering_category_features_id_seq webapp_user_
_pg_restore: error: could not execute query: ERROR:  syntax error at or near "AS"_
_LINE 2:     AS integer_

_pg_restore: error: could not execute query: ERROR:  relation "public.dim_sr_offering_category_features_id_seq" does not exist_

Incorrect version of postgres - reinstall postgres and/or update using above instructions

—————————
#### Running Migrate
_dyld: lazy symbol binding failed: Symbol not found: _PQresultMemorySize_
  _Referenced from: /Users/mpeters/.rbenv/versions/2.6.5/lib/ruby/gems/2.6.0/gems/pg-1.2.3/lib/pg_ext.bundle_
  _Expected in: /usr/local/lib/libpq.5.dylib_

```bash
gem uninstall pg
gem install pg
```