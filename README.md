# 🗿 Rock 📄 Paper 🧠 Brainrot

[![Brainrot Language](https://img.shields.io/badge/Brainrot-Language-orange)](https://brainrotlang.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Brainrot CI](https://github.com/araujo88/brainrot/actions/workflows/ci.yml/badge.svg)](https://github.com/araujo88/brainrot/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Version](https://img.shields.io/badge/version-1.0-blue)

A simple Rock Paper Brainrot is a meme-inspired programming language that translates common programming keywords into internet slang and meme references – the most bussin' language that'll have your code absolutely based!

## 🤔 What is Brainrot?

Brainrot is a C-like programming language where traditional keywords are replaced with popular internet slang. For example:

- `void` → `skibidi`
- `int` → `rizz`
- `for` → `flex`
- `return` → `bussin`

## 📋 Requirements

To build and run the Brainrot compiler, you'll need:

- GCC (GNU Compiler Collection)
- Flex (Fast Lexical Analyzer)
- Bison (Parser Generator)

### Installation on Different Platforms

#### Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install gcc flex bison libfl-dev
```

#### Arch Linux

```bash
sudo pacman -S gcc flex bison
```

#### macOS (using Homebrew)

```bash
brew install gcc flex bison
```

Some macOS users are experiencing an error related to `libfl`. First, check if `libfl` is installed at:

```
/opt/homebrew/lib/libfl.dylib  # For Apple Silicon
/usr/local/lib/libfl.dylib  # For Intel Macs
```

And if not, you have to find it and symlink to it. Find it using:

```
find /opt/homebrew -name "libfl.*"  # For Apple Silicon
find /usr/local -name "libfl.*"  # For Intel Macs
```

And link it with:

```
sudo ln -s /path/to/libfl.dylib /opt/homebrew/lib/libfl.dylib  # For Apple Silicon
sudo ln -s /path/to/libfl.dylib /usr/local/lib/libfl.dylib  # For Intel Macs
```

## 🚀 Building the Compiler

1. Clone the brainrot repository:

```bash
git clone https://github.com/Brainrotlang/brainrot.git
cd brainrot
```

2. Generate the parser and lexer:

```bash
bison -d -Wcounterexamples lang.y -o lang.tab.c
flex -o lang.lex.c lang.l
```

3. Compile the compiler:

```bash
make
```

NOTE: The gcc version we use to test is v13 if you get any warnings remove `-Werror` flag from the Makefile

## Installation

```bash
sudo make install
```

## Uninstall

```bash
sudo make uninstall
```

## 💻 Clone This Repo

1. Clone the game repo

```bash
git clone https://github.com/Brage1025/rock-paper-brainrot.git
cd rock-paper-brainrot
```

2. Run the Game:

```bash
./brainrot < rps_game.brainrot
```

## ⚠️ Requirements

Current limitations include:

- Brainrot Compiler (built from source)
- Linux/macOS Terminal (should work on Windows WSL too)
- Basic C compilation tools (make, gcc)

## 🔌 Game Rules

1. Rock 🗿 beats Scissors ✂️
2. Scissors ✂️ beats Paper 📄
3. Paper 📄 beats Rock 🗿
4. Same choice results in a tie

## 🙏 What I Learned And Why

- This project is created for my educational purpose only
- Brainrot is not good to use at all
- Please don't use it seriously

---

<div align="center">

Created by Brage1025

_"To &lt;div&gt; or not to &lt;div&gt;, that is the question."_

</div>
