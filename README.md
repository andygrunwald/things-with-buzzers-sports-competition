# things with buzzers: sports competition

> **Project status:** This frontend was built for a single event in 2019 and is not developed further.
> If you want to reuse it, please fork the repository.
> This may change in the future.

A sports competition frontend for _things with buzzers_.

> For more context, we recommend reading [things with buzzers: building them](https://andygrunwald.com/blog/things-with-buzzers-building-your-own-game-show-buzzers/) and [things with buzzers: a sports competition](https://andygrunwald.com/blog/things-with-buzzers-a-sports-competition/).

<p align="center">
  <img src="images/scoreboard.png" title="The scoreboard" alt="The scoreboard">
</p>

Used in a local functional fitness gym (iFunc) for a [Hyrox](https://hyrox.com/) pre-event.

<p align="center">
  <img src="images/buzzer-setup-frontends.png" title="The finished product: Four buzzers, a Raspberry Pi incl. hat" alt="The finished product: Four buzzers, a Raspberry Pi incl. hat">
</p>

_You are missing the context, what this is all about?_
Have a look at

* [(1) things with buzzers: Jeopardy! frontend](https://github.com/andygrunwald/things-with-buzzers-jeopardy)
* [(2) things with buzzers: websocket](https://github.com/andygrunwald/things-with-buzzers-websocket)
* [(3) things with buzzers: hardware](https://github.com/andygrunwald/things-with-buzzers-hardware)

## Features

* Stopwatch per heat
* Stopwatch is stopping automatically, once all heat athletes finished
* Clickable names to indicate which athletes time should be stopped next (e.g., if someone outpaces another athlete)
* Scoreboard to see who is the fastest athlete

## Limitations

The scoreboard is 100% static.
No data is persisted at the server.

## Usage and deployment

This frontend should be used in combination with [things with buzzers: websocket](https://github.com/andygrunwald/things-with-buzzers-websocket).

1. Install [things with buzzers: websocket](https://github.com/andygrunwald/things-with-buzzers-websocket)
2. Clone this repository into the `/static/` folder: `git clone git@github.com:andygrunwald/things-with-buzzers-sports-competition.git static/twb-sports-competition/`
3. Start the `twb-websocket` binary
4. Open a browser and visit http://192.168.4.1/static/twb-sports-competition/index.html
5. Enjoy!

## License

The code in this repository is licensed under the [Apache License 2.0](LICENSE).

These files come from others and are **not** covered by it:

| File | Source | Terms |
|---|---|---|
| `audio/cheering.mp3` | [SoundBible: Cheering 3](http://soundbible.com/478-Cheering-3.html) | Personal use only |
| `js/jquery.stopwatch.js` | Based on [this Stack Overflow answer](https://stackoverflow.com/a/10065370) by David Hellsing | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `js/jquery-*.min.js` | [jQuery](https://jquery.com/) | [MIT](https://jquery.com/license/) |
| `img/logo.png` | Logo of the iFunc gym | All rights with its owner |

If you reuse this project, replace the sound and the logo with your own.
