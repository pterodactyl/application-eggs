# VoySpeak Server

## [Official Website](https://voyspeak.com)

VoySpeak is a voice server based on TeaSpeak with built-in music bots, a music web panel and a web client
([web.voyspeak.com](https://web.voyspeak.com)). Clients: VoySpeak desktop and web.

## Server Ports

| Port                  | Default       | Protocol | Description                                         |
|-----------------------|---------------|----------|-----------------------------------------------------|
| Voice (primary)       | 9987          | UDP+TCP  | Voice (UDP) and web client (TCP), same port number  |
| Query                 | 10101         | TCP      | ServerQuery                                         |
| File transfer         | 30303         | TCP      | File transfer                                       |
| Music web panel       | 8180          | TCP      | Music web panel, login with the query credentials   |
| WebRTC                | 50000 - 50019 | UDP      | Audio in the web client, one allocation per port    |

Every port needs an allocation, and the port variables have to match the allocations.

## Notes

- **First start:** the console prints the serveradmin query login, its password and the privilege key once. Save them.
- **License:** without a license key one virtual server with up to 500 slots runs. Set the key in the variable
  (written during installation) or upload `license.key` next to `config.yml`. Licenses: [voyspeak.com](https://voyspeak.com).
- **Update:** set the version (or keep `latest`) and reinstall. The database, `config.yml`, `license.key`, `files/`
  and own changes to `providers/*.ini` are kept.
- **Console commands:** `help`, `info`, `passwd`, `reload config`, `shutdown now <reason>`.
- **Weblist:** the server announces itself in the public server list. Disable it per virtual server with the query
  command `serveredit virtualserver_weblist_enabled=0`.
