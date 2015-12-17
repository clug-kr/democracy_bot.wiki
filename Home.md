Welcome to the democracy_bot wiki!

**How To Compile (till commit 48aa07e)**

1. Open `src/Settings.hs`
2. Set `token` to your bot token
3. run `cabal build`


**How To Compile (since commit 604032f)**

1. Create `token.txt` at the same directory wherein you execute the bot.
 * For example, if the bot program is at `src/dist/` and from `src/` you run `src/dist/bot-program`, locate `token.txt` in `src/`.
2. `token.txt` should only contain your bot's token
3. run `cabal build`