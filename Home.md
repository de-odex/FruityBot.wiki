oh hi there.
Supports all modes, except standard.

FruityBot is a bot for osu!'s IRC server that messages the user the projected performance points they can get with certain variables.

---
Commands are:
* `/np` - Displays the pp at varying accuracies and full combo/varying scores for the map you were listening to
* `!acc (acc) [(combo)x (miss)m|(score)s|(miss)m]`  - Displays the pp at indicated variables for the map you last did /np for
  * example (catch): `!acc 99.5 265x 5m`
  * example (mania): `!acc 94.36 875342s`
  * example (taiko): `!acc 91 30m`
* `!with (mods)` - Displays the pp at indicated mods for the map you last did /np for
  * example: `!with hdfl`
* `!set [mode [catch|mania|taiko]]` - Set's your /np mode when you /np a standard map
  * example: `!set mode taiko`
* `!h[elp]` - Sends you a link to this page
* `!uptime` - Sends you the uptime of the bot
* `!time` - Sends the local time of the bot. Never useful, just added it in from boredom
* ~`!botreport (text)` - Sends me a log file with text you include~ Broken temporarily; DM me on Discord (dex#5580) to report
* `!r[ecommend]` - Recommends a map to you, using your top plays
* `!replay` - np, but for the last played map
***
