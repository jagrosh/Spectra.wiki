# **⚠ Spectra's Logging and Moderation Features Are Discontinued**
## Please find other bots, such as [Vortex](https://github.com/jagrosh/Vortex/wiki) for these features.
## Read through previous #announcements in [the support server](https://invite.gg/jagrosh) for more information

### The information on this page is no longer relevant
```
### Introduction
In a _slight_ contrast to the [[Serverlog Feed Parameters]], the parameters for the modlog are very simple. Simply add the parameters listed below when setting up the modlog feed to disable individual items from the modlog (all are enabled by default)

### Actions
| Action | Parameter | Explanation |
| ------ | --------- | ----------- |
| Kicks | -kick | Disables logging kicks |
| Mutes | -mute | Disables logging mutes and unmutes |
| Cleans | -clean | Disables logging cleans |
| Manual (Discord Client) Bans | -manualban | Disables logging bans/unbans message sent when un/banning someone _not_ via command (the message that does not include a moderator name) |
| Manual (Discord Client) Kicks | -manualkick | Disabled logging kicks message sent when someone is kicked from the server | 
| Command-driven Ban | -commandban | Disables logging bans/unbans when using Spectra's command |
| Command-driven softban | -commandsoftban | Disables logging softbans |

### Examples
* Only-bans log: `-mute -kick -clean`
* Only command-driven log: `-manualban`

### FAQ
Q: How many options can I chain together?<br>
A: As many as you like! Customize it to your liking<br><br>
Q: Where do I put the options?<br>
A: In the command that you use to set the log. Ex: `%feed modlog #channel_name -manualban -clean`
```