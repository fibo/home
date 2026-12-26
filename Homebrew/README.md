# Homebrew

I am using [Homebrew](https://brew.sh/) as the package manager for my Mac. If there were not _Homebrew_ I will probably consider Mac as an OS to do development.

Add shebang to [setup.sh](./setup.sh)

```sh
#!/bin/sh
```

Do not ask for confirmation before installing.

```sh
export HOMEBREW_NO_ASK=1
```

Turn analytics off.

```sh
brew analytics off
```

You can check which _formulas_ are installed with

	brew leaves

## Software

### Node.js

Install latest [Node.js](https://nodejs.org/) stable version

```sh
brew install node
```

#### Global npm packages

##### TypeScript

Install [TypeScript](https://www.typescriptlang.org/) and Node type definitions

```sh
npm install typescript @types/node --global
```

##### markdown2code

Install [markdown2code](https://www.npmjs.com/package/markdown2code), which is used also in this repository

```sh
npm install markdown2code --global
```

##### SVGO

Install [SVGO](https://svgo.dev/), a tool to optimize SVG files

```sh
npm install svgo --global
```

## CLI tools

These are few CLI tools I want to be installed on my Mac. Most of them are development tools.

<!-- keep alphabetical order for CLI tools -->

### AWS CLI

The [AWS CLI](https://formulae.brew.sh/formula/awscli) is a unified tool to manage your AWS services.

```sh
brew install awscli
```

### direnv

[direnv](https://direnv.net/) can load and unload environment variables depending on the current directory.

```sh
brew install direnv
```

### fzf

The [fzf](https://junegunn.github.io/fzf/) is a _command-line fuzzy finder_.

```sh
brew install fzf
```

### Git

Install the latest [Git](https://git-scm.com/) version.

```sh
brew install git
```

### GitHub CLI

[GitHub CLI](https://cli.github.com/) brings GitHub to the terminal. I use it mainly for AI tasks.

```sh
brew install gh
```

Login with

	gh auth login

Check login status with

	gh auth status

### ImageMagick

[ImageMagick](https://formulae.brew.sh/formula/imagemagick) is a tool suite to create, edit, compose, or convert bitmap images.

```sh
brew install imagemagick
```

### jq

[jq](https://jqlang.org/) is a command-line JSON processor.

```sh
brew install jq
```

### Lefthook

[Lefthook](https://lefthook.dev/) is a fast Git hooks manager.

```sh
brew install lefthook
```

### Mole

With [Mole](https://github.com/tw93/Mole) you can easily clean your Mac.

```sh
brew install mole
```

### Neovim

Of course [Neovim](https://neovim.io/) is my favourite editor.

```sh
brew install neovim
```

### oxfmt

[oxfmt](https://oxc.rs/docs/guide/usage/formatter) is a fast formatter for JavaScript and TypeScript, it supports also other files like JSON, CSS, Markdown, YAML.

```sh
brew install oxfmt
```

### pyenv

Install [Simple Python version management](https://github.com/pyenv/pyenv)

```sh
brew install pyenv
```

### rclone

[rclone](https://rclone.org/) syncs files and directories to and from cloud storage providers.

```sh
brew install rclone
```

### ripgrep

The [ripgrep](https://github.com/burntsushi/ripgrep) CLI _recursively searches directories for a regex pattern while respecting your gitignore_.

```sh
brew install ripgrep
```

### rumdl

[rumdl](https://rumdl.dev/) is a _Markdown linter and formatter_ also used in this repo. In particular the [MD057 rule](https://rumdl.dev/md057/) is extremely useful, it checks for broken (internal) links.

```sh
brew install rumdl
```

### rust-analyzer

[rust-analyzer](https://rust-analyzer.github.io/) is an implementation of LSP for Rust.

```sh
brew install rust-analyzer
```

### shfmt

[shfmt](https://github.com/mvdan/sh) is a shell parser, formatter, and interpreter.

```sh
brew install shfmt
```

### Task

[Task](https://taskfile.dev/), the modern task runner, is also used in this repository.

```sh
brew install go-task
```

### tree

[tree](https://oldmanprogrammer.net/source.php?dir=projects/tree) lists directory contents in a tree-like format.

```sh
brew install tree
```

### typescript-language-server

[typescript-language-server](https://github.com/typescript-language-server/typescript-language-server) is an

> Unofficial TypeScript & JavaScript Language Server

It is used by many LSP related tools.

```sh
brew install typescript-language-server
```

### Wrangler

[Wrangler](https://developers.cloudflare.com/workers/wrangler/) is the Cloudflare Developer Platform CLI.

```sh
brew install wrangler
```

### z

The [z](https://github.com/rupa/z) util let you _jump around_ quickly to folders

```sh
brew install z
```
