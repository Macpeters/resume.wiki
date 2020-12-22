# SQL

* [SQL Cheat Sheet](https://www.educba.com/cheat-sheet-sql/)
* [SQL Tutorial](https://www.sqltutorial.org/wp-content/uploads/2016/04/SQL-cheat-sheet.pdf)

## Troubleshooting

mysql 2 
- error installing mysql2 failed to build gem native extension
```bash
gem install mysql2 -v '0.5.3' -- --with-ldflags=-L/usr/local/opt/openssl/lib --with-cppflags=-I/usr/local/opt/openssl/include
```

- Library not loaded: /usr/local/opt/openssl/lib/libssl.1.0.0.dylib
- Reason: image not found - /Users/mpeters/.rbenv/versions/2.6.5/lib/ruby/gems/2.6.0/gems/mysql2-0.5.3/lib/mysql2/mysql2.bundle

Check .zschrc
```
export LDFLAGS="-L/usr/local/opt/openssl/lib"
export CPPFLAGS="-I/usr/local/opt/openssl/include"
export PKG_CONFIG_PATH="/usr/local/opt/openssl/lib/pkgconfig"
```

```bash
brew upgrade openssl
brew update && brew upgrade ruby-build
rbenv install 2.4.2

rbenv uninstall 2.5.3
rbenv install 2.5.3

brew reinstall openssl
 
rbenv install 2.4.2
brew tap —repair
brew doctor

brew remove openssl  
brew install openssl
```