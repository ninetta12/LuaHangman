# LuaHangman
A hangman game that can be played in the terminal, made in Lua!

<p align="center">
  <img src="https://github.com/ninetta12/LuaHangman/blob/main/assets/Screenshot_20261220_132142.png?raw=true">
</p>


# Install dependencies
- lua
- dkjson

----
**DNF** (for Fedora, etc)
```
sudo dnf install lua luarocks && sudo luarocks install dkjson
```


----
**APT** (for Debian, Ubuntu, Mint, etc)
```
sudo apt install lua luarocks && sudo luarocks install dkjson

```
----
**BREW** (for Linux, macOS, etc)
```
brew install lua luarocks && luarocks install dkjson
```
----
# Installation
Do the following terminal commands in the correct order.

Make a clone of this repository.
```
git clone https://github.com/ninetta12/LuaHangman
cd LuaHangman
```

Run the game
```
lua LuaHangman.lua
```
-----

# How to play
type the letter you want to try at the end of the command that launches the game. Like this!
```
lua LuaHangman.lua a
```


You can give up with -giveup . This resets the game, and you'll get a new word.
```
lua LuaHangman.lua -giveup
```

To see more things you can do, use -help .
```
lua LuaHangman.lua -help
```
