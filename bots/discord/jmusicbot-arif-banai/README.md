# JMusicBot (arif-banai fork)

___

## Authors / Contributors

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/jagrosh">
                <img src="https://avatars.githubusercontent.com/u/12754382" width="50px;" alt=""/><br /><sub><b>John Grosh</b></sub>
            </a>
            <br />
            <a href="https://github.com/jagrosh/MusicBot/commits?author=jagrosh" title="Original Bot Creator">🤖</a>
        </td>
        <td align="center">
            <a href="https://github.com/arif-banai">
                <img src="https://avatars.githubusercontent.com/u/6625454" width="50px;" alt=""/><br /><sub><b>arif-banai</b></sub>
            </a>
            <br />
            <a href="https://github.com/arif-banai/MusicBot/commits?author=arif-banai" title="Fork Maintainer">💻</a>
        </td>
        <td align="center">
            <a href="https://github.com/parkervcp">
                <img src="https://avatars.githubusercontent.com/u/1207679" width="50px;" alt=""/><br /><sub><b>parkervcp</b></sub>
            </a>
            <br />
            <a href="https://github.com/parkervcp/eggs/commits?author=parkervcp" title="Original JMusicBot Egg Creator">🥚</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

## Bot Description & Features

This egg runs the maintained fork [arif-banai/MusicBot](https://github.com/arif-banai/MusicBot) of [jagrosh/MusicBot](https://github.com/jagrosh/MusicBot). The original egg for the upstream bot is [jmusicbot](../jmusicbot).

From the fork's [GitHub](https://github.com/arif-banai/MusicBot):
> A Discord music bot that's easy to set up and run yourself!

- Slash commands and an interactive now playing panel (buttons, queue, history, playlists, favorites)
- YouTube, SoundCloud, Bandcamp, Vimeo, Twitch, Bilibili, radio streams and local files
- Spotify links (played from YouTube), optional yt-dlp library
- Server-specific "DJ" role, optional HTTP proxy, DAVE (end-to-end encrypted voice) support
- No external keys needed (besides a Discord bot token)

___

## Requirements

- **Java 25** (the egg uses `ghcr.io/pterodactyl/yolks:java_25`).
- The upstream project requires **glibc 2.38 or newer** for its native audio libraries (JDave / udpqueue).
- In the [Discord Developer Portal](https://discord.com/developers/applications) enable **Message Content Intent** (Bot -> Privileged Gateway Intents). Without it the bot cannot see commands.
- A **bot token** (Bot -> Reset Token). The Application ID, Public Key and Client Secret are not bot tokens.

___

## Configuration

- Set at least `Discord Bot Token` and `Bot Owner ID` in the Startup Variables before the first start.
- Before every start the launcher asks Discord whether the token is valid. If Discord rejects it (HTTP 401), the server stops with a clear error message. Without this check the bot exits silently with exit code 0.
- Startup Variables are passed to the bot as environment variables (JMusicBot 0.10.0 or newer). They take precedence over `config.txt` and are never written into it. Empty variables are ignored by the bot.
- Settings that are not available as Startup Variables can be edited in `config.txt` with the File Manager. See the [config reference](https://arif-banai.github.io/MusicBot/reference/config/).
- Restart the server after changing `config.txt`.

___

## Updating

- **Auto Update** (`AUTO_UPDATE`, default `1`): on every start the launcher checks the newest GitHub release and installs it when it differs from the installed version. The previous jar is kept as `JMusicBot.previous.jar`. If the check or download fails, the installed version is started.
- Set `Auto Update` to `0` to keep the installed version.
- **Bot Version** (`BOT_VERSION`, default `latest`): a fixed version such as `0.9.0` installs exactly that release, even if `Auto Update` is `0`. Use it to pin or to roll back.
- Re-installing the server always fetches the newest release. `config.txt`, playlists and other files are kept.
- The launcher is stored in `launcher.sh` and the installed version in `.jmusicbot-version`.

___

## Memory

The launcher derives the Java heap from the server memory limit: heap = memory limit minus `Java Memory Buffer (GB)` (default `8`). If the buffer does not fit the limit (heap below 256 MB or below 25% of the limit), 75% of the limit is used. Direct memory is limited to 10% of the limit and Java exits on `OutOfMemoryError`. Extra flags can be added with `Java Options`.

___

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `Discord rejected the bot token (HTTP 401)` | Reset the token in the Developer Portal and paste the new one without quotes. |
| Bot exits after a few seconds without an error | Set `Log Level` to `debug`, check `Message Content Intent`, try an older version with `Bot Version`. |
| YouTube: "Sign in to confirm you're not a bot" | Set `YouTube OAuth Login` to `true`, restart and follow the code shown in the console. Use a separate Google account. |
| Server stays on "Starting" | The panel waits for the console line `Finished Loading`. |

___

## Server Ports

There are no ports required for JMusicBot.
