# Code Environment

# Shell

* [iTerm2](https://iterm2.com/)
* [Oh-my-zsh](https://ohmyz.sh/)
* [Dracula Theme](https://draculatheme.com/)
* [3 VS Code Extensions for Rails](https://dev.to/vvo/the-three-extensions-you-need-for-rails-in-vs-code-5h7j)


# Databases
* Mysql
* [Postgres (necessary for Heroku)](https://github.com/Macpeters/resume/wiki/PostGres)


# Installing Rails
* [Install Ruby on MacOS](https://github.com/monfresh/install-ruby-on-macos)

## [Homebrew](https://docs.brew.sh/Installation)

```bash
$ brew install rbenv
$ RUBY_CONFIGURE_OPTS="--with-openssl-dir=$(brew --prefix openssl)" rbenv install 2.6.6 # uses brew's openssl
# go grab a coffee, these commands might take a while (~10 minutes or more)

# modify bash to use rbenv ruby over system default
$ echo 'export RBENV_VERSION=2.6.6' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```

If build failed, try looking at the following links:
* [Clean up the working Tree Error](https://stackoverflow.com/questions/26568713/inspect-or-clean-up-the-working-tree-error-when-installing-ruby-2-1-3-on-mac-os)
* [Mac OS Big Sur ffi_prep_closure issue](https://github.com/ffi/ffi/issues/869)
* [Include FFI in OSX](https://stackoverflow.com/questions/48308803/how-to-include-ffi-in-os-x)
* [ctype.h missing](https://github.com/puma/puma/issues/2304)
```bash
RUBY_CFLAGS=-DUSE_FFI_CLOSURE_ALLOC rbenv install 2.6.6
```

### Path/Rbenv
PATH should contain rbenv, and it should be the last setting in ~/.bash_profile.  [More Info](https://stackoverflow.com/questions/10940736/rbenv-not-changing-ruby-version)
`$ env | grep PATH`

Add rbenv to PATH
`export PATH="$HOME/.rbenv/bin:$PATH" `
`eval "$(rbenv init -)" `


## Cloning a repo
* If authentication fails while trying to clone a repo (on a new machine), try generating an ssh key and saving that in github settings: [Generating and SSH Key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)


## Yarn
### Install yarn.  It can be done via npm (npm install yarn), but that was failing for me (or rather, yarn continued to be 'command not found'.  I was also getting a [timeout issue](https://github.com/yarnpkg/yarn/issues/8242) which I fixed with ```bash
yarn config set network-timeout 300000
```

```bash
brew install yarn
```

### Ensure yarn packages are up to date
```bash
yarn install --check-files
```


## Config

ZSHRC
```
alias be='bundle exec'
alias clobber='be rake assets:clobber'
alias down='./infra/qa-down'
alias gc='bundle exec git commit -m'
alias fetch='git fetch --all --prune'
alias gp='bundle exec git push origin'
alias hepers='heroku accounts:set hm-personal'
alias hetech='heroku accounts:set hm-tech'
alias mama='CONFIG_ASSETS_DEBUG=false bundle exec rails s -u puma -b 127.0.0.1'
alias mamass='bundle exec rails s -u puma -b 127.0.0.1'
alias migrate='bundle exec rake db:migrate'
alias nv="nvm use 16.16.0"
alias precompile='bundle exec rake assets:precompile'
alias qa='heroku run rails c -a'
alias reset='git reset --hard origin/main'
alias routes='be rails routes | grep'
alias running='lsof -i tcp:3000'
alias runningw='lsof -i tcp:3035'
alias sidekiq='bundle exec sidekiq -q critical,8 -q default,3 -q carrierwave -q mailer -c 5
alias src='source ~/.zshrc'
alias webpack='./bin/webpack-dev-server'
alias yc='yarn codegen'
alias yi='yarn install'
alias zsh='code ~/.zshrc'
```


## Gitconfig

### pull up the config
```bash
git config --global --edit
```

### Add an alias
```bash
git config --global alias.co checkout
```

### Some Aliases shown in .gitconfig
```
[alias]
    st = status -sb
    ci = commit
    co = checkout
    br = branch
    cp = cherry-pick
    cps = cherry-pick -s
    today = diff @{yesterday}.. --stat
    meh = commit --amend
    wdiff = diff --word-diff=color
    wshow = show --word-diff=color
    lasttag = describe --tags --abbrev=0
    branches = branch -vv
    autotrack = "!x() { b=`git symbolic-ref -q --short HEAD` && git branch -u \"origin/$b\" || echo \"error: not a branch\"; }; x"
    slog = log --pretty=format:"%C(auto,yellow)%h%C(auto)%d\\ %C(auto,reset)%s\\ \\ [%C(auto,blue)%cn%C(auto,reset),\\ %C(auto,cyan)%ar%C(auto,reset)]"
    glog = log --graph --pretty=format:"%C(auto,yellow)%h%C(auto)%d\\ %C(auto,reset)%s\\ \\ [%C(auto,blue)%cn%C(auto,reset),\\ %C(auto,cyan)%ar%C(auto,reset)]"
    gflog = log -p --cc --graph --decorate
    wtf = log --pretty=format:"%C(auto,yellow)%h%C(auto)%d%C(auto,reset)\\ by\\ %C(auto,blue)%cn%C(auto,reset),\\ %C(auto,cyan)%ar%C(auto,reset)%n\\ %s%n" --stat
    unci = reset HEAD^
    uncommit = reset HEAD^
    ls = ls-files
    rup = !git remote update `git rev-parse --symbolic-full-name HEAD@{u}|cut -d/ -f3`
    in = !git wtf HEAD..HEAD@{u}
    out = !git wtf HEAD@{u}..HEAD
    killbranches = !git branch | grep -v '\\bmaster\\b' | xargs git branch -d 2> /dev/null
    sync = !git pull && git push
    comerge = "!x() { target=`git symbolic-ref HEAD`; git co $1; git merge $target; }; x"
    ours = "!f() { git checkout --ours -- $@ && git add -- $@; }; f"
    theirs = "!f() { git checkout --theirs -- $@ && git add -- $@; }; f"
    assume = update-index --assume-unchanged
    unassume = update-index --no-assume-unchanged
    unassumeall = "!git assumed | xargs git update-index --no-assume-unchanged"
    assumed = "!git ls-files -v | grep ^h | cut -c 3-"
    authors = shortlog -sn
    serve = daemon --verbose --export-all --base-path=.git --reuseaddr --strict-paths .git/
    serveall = daemon --verbose --export-all --base-path=. --reuseaddr .
    addpr = "!f() { git fetch origin pull/$1/head:pr/$1; }; f"
```

## Bundler Version

```bash
gem uninstall bundler
gem install bundler --version '1.17'
bundle _1.17_ install
```
