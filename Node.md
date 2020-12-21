[Node.js](https://nodejs.org) is a prerequisite for various development tasks. It is best to use [NVM](https://github.com/creationix/nvm) as a node version manager to manage multiple node versions. The following guide will help you setup node.js using the standard ITRG method.

* [Node Version Manager](https://github.com/creationix/nvm)
* [Node.js Long-term Support Working Group](https://github.com/nodejs/LTS)
* [NodeSource Node.js and io.js Binary Distributions](https://github.com/nodesource/distributions)

Installing NVM & Node.js
------------------------

#### Install NVM

```bash
# NOTE: This is the preferred way to install NVM as the Homebrew version is unsupported
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
```

#### Shell Profile Setup

Add the following to your `~/.zshrc` file (or equivalent shell profile):

*NOTE: You may not need to add this if you are using the [ITRG Dotfiles](https://github.com/InfoTech/dotfiles) (includes a zsh nvm plugin). Just make sure you pull the latest before continuing.*

```bash
# place this after nvm initialization!
autoload -U add-zsh-hook
load-nvmrc() {
  local node_version="$(nvm version)"
  local nvmrc_path="$(nvm_find_nvmrc)"

  if [ -n "$nvmrc_path" ]; then
    local nvmrc_node_version=$(nvm version "$(cat "${nvmrc_path}")")

    if [ "$nvmrc_node_version" = "N/A" ]; then
      nvm install
    elif [ "$nvmrc_node_version" != "$node_version" ]; then
      nvm use
    fi
  elif [ "$node_version" != "$(nvm version default)" ]; then
    echo "Reverting to nvm default version"
    nvm use default
  fi
}
add-zsh-hook chpwd load-nvmrc
load-nvmrc
```

#### Restart Your Terminal Shell

Quit and restart your terminal / shell session.

#### Install Node.js Versions -- check .nvmrc file in the project (i.e. DDR-Reports) for the current version number

```bash
# Install the most recent stable version of node.js
nvm install [node_version]

# OPTIONAL: Set the default node version for all new shells:
nvm alias default [node_version]
```

#### Install NPM Versions

When using NVM, the npm version is global to current node version being used. Some build systems (i.e. babel v6+) require a specific version of npm. If this is the case, you should install the desired version (i.e. >= v3). See the application requirements for details. Check .npm-version file in the project (i.e. DDR-Reports) for the current version number

```bash
# Ensure you are using the desired node version
nvm use [node-version]

# Ensure you have the latest npm package manage
npm install -g npm@[npm-version]
```
