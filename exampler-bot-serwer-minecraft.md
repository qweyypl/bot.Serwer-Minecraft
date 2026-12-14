# exampler-bot-serwer-minecraft

> **Nagłówek**
> - `/srv/src/voltcraft/examplers/cleancode-exampler.md`: zasady kodu (wymagany)
> - `/srv/src/voltcraft/examplers/default-exampler.md`: wzór examplera (wymagany)
> - `/srv/src/voltcraft/examplers/exampler-voltsdk-api.md`: `voltapi-sdk` (`link.redeem`, `messages`, logowanie, sync, weryfikacja)
> - `/srv/src/voltcraft/examplers/exampler-voltgateway.md`: przez bramę idą wszystkie dane bota
> - `/srv/src/voltcraft/examplers/exampler-voltcore.md`: komenda `/discord` w grze, która wystawia kod (`VOLT-API.Codes`)
> - `/srv/src/voltcraft/examplers/exampler-bot-logi.md`: bot Logi wysyła błędy tego bota i logi weryfikacji
> - `/srv/src/voltcraft/bot/serwer-minecraft/index.js`: start bota i rejestracja komend
> - `/srv/src/voltcraft/bot/serwer-minecraft/commands/minecraft.js`: komenda `/minecraft`
> - `/srv/src/voltcraft/bot/serwer-minecraft/messages.json`: domyślne teksty komendy
> - `/srv/src/voltcraft/node/voltsdk-api/link.js`: logika łączenia kont
> - `/srv/src/voltcraft/plugins/voltcore/src/main/java/pl/_qweyy/voltcore/command/DiscordCommand.java`: strona gry (kod z `/discord`)
> - `/var/lib/voltos/volumes/gzrhjze37b8u/` (node1): wolumin VoltOS z działającym botem

## Nazwa projektu
Serwer-Minecraft (główny bot Discord sieci, id `VoltCraft`)

## Krótki opis
Główny bot VoltCraft na serwerze Discord sieci. Daje graczom komendę `/minecraft <kod>`, która łączy konto Discord z kontem Minecraft (kod z komendy `/discord` w grze). Połączenie uruchamia synchronizację pseudonimów i rang oraz weryfikację na wszystkich serwerach Discord sieci.

## Długi opis
- **Id bota**: `VoltCraft` (`BOT_ID` w `index.js`). Jego serwer jest „głównym” serwerem sieci: `sdk.verify` bierze id głównego serwera z klucza `VOLTCRAFT_GUILD` w `.env` SDK, tam działa panel weryfikacji (captcha albo kod z gry, przełącznik `verifyMcLink` w `Config/VoltAPI-SDK`).
- **Start**: `sdk.mongo.connect()` → `sdk.bot.main('VoltCraft')` → `sdk.messages.load('VoltCraft', messages.json)` → po `clientReady` aktywność, `sdk.sync.start`, `sdk.verify.start(client, 'VoltCraft')` i rejestracja komend slash na głównym serwerze (`guild.commands.set`, id serwera z `main.Discord.Guild`; gdy serwer niedostępny: błąd w logu, komendy się nie rejestrują).
- **Komendy**: każdy moduł w `commands/` eksportuje `{ data, execute }`; `data` jest getterem, bo opis i opcje czytają teksty z bazy. Dziś jedna: `/minecraft`. Błąd komendy jest tylko logowany (`console.error`, trafia do `VOLT-LOGS.BotErrors`); użytkownik zostaje bez odpowiedzi (zwłoka `deferReply` ephemeral).
- **Przebieg `/minecraft <kod>`**: `link.redeem(kod, user)`:
  1. konto Discord lub gracz już połączony → `{ linked: nick }` → tekst `already`;
  2. kod jest jednorazowy: `findOneAndDelete` w `VOLT-API.Codes` po `_id` = kod wielkimi literami; brak lub `ExpireAt` w przeszłości → `null` → tekst `invalid`;
  3. kasuje stan rang tego konta z `VOLT-API.RankSync`, zapisuje nazwę konta w `VOLT-BOT.DiscordAccounts` (`Name`, `Username`), a potem `Accounts.Recover.DiscordId = <id Discord>` w `VOLT-MINECRAFT` (tylko gdy gracz nie ma jeszcze tego pola) → `{ uuid, nick }` → tekst `success`.
  Zapis `Recover.DiscordId` budzi change streamy `sync.js` i `verify.js` we wszystkich botach (pseudonim `[prefiks] nick`, rangi, rola zweryfikowanego).
- **Teksty**: `VOLT-BOT.Messages/VoltCraft`, obiekt `minecraft` (`description`, `option`, `success`, `already`, `invalid`). Brakujące klucze dopisuje `messages.load` z `messages.json`; zmiana w bazie działa bez restartu (change stream). `{e:nazwa}` = pikselowa emotka aplikacji bota (SDK wgrywa je z `emojis/`), `{nick}` podstawiane przez `messages.text`.
- **Dane i brama**: wszystko przez VoltGateway (`gateway.json` SDK). Klient bramy musi mieć scope na `VOLT-BOT`, `VOLT-API`, `VOLT-LOGS` i `VOLT-MINECRAFT` (`Accounts`, `PlayersData`); brak scope = `403 FORBIDDEN` w logu.
- **Klucze Discorda**: `.env` biblioteki, `VOLTCRAFT_TOKEN`, `VOLTCRAFT_GUILD` itd. (id bota `VoltCraft` → `VOLTCRAFT_`); nie w bazie, nie w repo.
- **Wersja**: `package.json` `1.0.0`; opisany stan 2026-12-13. Bez budowania: `npm install && npm start` (`node .`).
- **Wdrożenie**: aplikacja VoltOS na node1 (`node:20-bookworm-slim`, `node index.js`, wolumin `/var/lib/voltos/volumes/gzrhjze37b8u`, host `127.0.0.1:30101`), restart przez panel VoltOS. Repo kopii `qweyypl/bot.Serwer-Minecraft` (VoltBackup). README mówi o pm2 `VoltCraft` w `/var/bots` i o `.env` z danymi Mongo: nieaktualne.

## Struktura projektu
```text
/srv/src/voltcraft/bot/serwer-minecraft/
├── index.js              start, rejestracja komend slash na głównym serwerze, obsługa InteractionCreate
├── commands/minecraft.js /minecraft <kod>: link.redeem + teksty z Messages
└── messages.json         domyślne teksty (minecraft.description/option/success/already/invalid)
```

## Przykłady kodu
**Dodanie nowej komendy slash.**
```js
// commands/ping.js
const { SlashCommandBuilder, MessageFlags } = require('discord.js');
const { messages } = require('voltapi-sdk');

module.exports = {
    get data() {                                  // getter: teksty są dopiero po messages.load
        return new SlashCommandBuilder().setName('ping').setDescription(messages.text('VoltCraft', 'ping.description'));
    },
    async execute(interaction) {
        await interaction.reply({ content: 'pong', flags: MessageFlags.Ephemeral });
    },
};
// index.js: dopisz require('./commands/ping') do tablicy commands i klucz ping.* do messages.json
```

**Łączenie konta z kodu (jak w `/minecraft`).**
```js
const result = await link.redeem(interaction.options.getString('kod'), interaction.user);
// { uuid, nick }  połączono
// { linked: nick } to konto Discord albo ten gracz jest już połączony
// null            kod nie istnieje, wygasł albo gracz ma już inne konto Discord
```

**Odczyt tekstu z podstawieniem.**
```js
messages.text('VoltCraft', 'minecraft.success', { nick: 'Steve' });  // String; brak klucza = zwraca sam klucz
```

## Zestawienie obiektów i typów
| Rzecz | Typ | Opis |
|---|---|---|
| `/minecraft <kod>` | komenda slash (ephemeral) | opcja `kod` (string, wymagana) |
| `commands[]` | `{ data: SlashCommandBuilder, execute(interaction) }` | rejestr komend w `index.js` |

| Dane | Gdzie | Kto zapisuje | Pola |
|---|---|---|---|
| `Config/VoltCraft` | `VOLT-BOT.Config` | człowiek | `Activity { text, status }`, `Verification { Channel, Role, Access }` |
| `Messages/VoltCraft` | `VOLT-BOT.Messages` | bot (domyślne) / człowiek | `minecraft.{description,option,success,already,invalid}` |
| `Codes` | `VOLT-API` | gra (`/discord` w VoltCore) | `_id` kod (tekst), `Player` (UUID), `Nick`, `ExpireAt` (`date`, TTL); bot kasuje przy użyciu |
| `Accounts` | `VOLT-MINECRAFT` | proxy/gra; bot zapisuje | `Recover.DiscordId` (tekst, id Discord), `Nick` |
| `DiscordAccounts` | `VOLT-BOT` | SDK | `_id` id Discord, `Name`, `Username`, `Verify`, `Attempts`, `Kick.<bot>` |
| `RankSync` | `VOLT-API` | SDK | `_id` `serwer:konto`; bot kasuje wpisy konta przy łączeniu |

## Zmiany i zgodność z innymi projektami
Brak zmian wymagających poprawek w bocie. Układ `VOLT-MINECRAFT` z 2026-12-13 (Config `_id` = nazwa komponentu, `Counters`, `Ips.History`, `AllWins`/`AllLosses`) nie dotyka pól, z których bot korzysta (`Accounts.Recover.DiscordId`, `Accounts.Nick`). Wymaganie zgodności w drugą stronę: nie zmieniać nazwy ani typu `Accounts.Recover.DiscordId` oraz `VOLT-API.Codes` bez zmiany w VoltCore (`/discord`), VoltSite-API (`/discord/:id`) i SDK.
