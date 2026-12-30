# 🪙 Money SMP

Win a fight, collect a share of your opponent’s balance, then decide what to do with it. Keep it in your wallet, hand a banknote to a friend or fund your team’s treasury. Made by **GoldApic** for Paper.

[Plugin on Modrinth](https://modrinth.com/plugin/money-smp-1112) · [1.8.0 server JAR](https://github.com/Busuchanistaken/Money-SMP/releases/download/v1.8.0/MoneySMP-1.8.0.jar) · [Money SMP Resource Pack](https://github.com/Busuchanistaken/Money-SMP/releases/download/v1.8.0/Money-SMP-Resource-Pack-1.8.0.zip) · [Release notes](https://github.com/Busuchanistaken/Money-SMP/releases)

### Installation

1. Stop Paper and back up the world, player inventories and plugin data together. Replace the previous plugin JAR in `plugins/`. Keep the existing data folder.
2. Start the server. Merge your custom settings with the new defaults in `plugins/MoneySMP/config.yml`.
3. Enable the [Money SMP Resource Pack](https://github.com/Busuchanistaken/Money-SMP/releases/download/v1.8.0/Money-SMP-Resource-Pack-1.8.0.zip) in Minecraft without extracting it, or offer it to players using the two lines below in `server.properties`. Restart after editing.

~~~properties
resource-pack=https://github.com/Busuchanistaken/Money-SMP/releases/download/v1.8.0/Money-SMP-Resource-Pack-1.8.0.zip
resource-pack-sha1=6e3e00f03d5eaea68a3645a4cf8b774b37205049
~~~

### First steps

| Command | What to try |
| --- | --- |
| `/wallet` | Withdraw a note or confirm a payment. Right-click a note in your main hand to redeem it. |
| `/teams` | Choose a gemstone to see its members. The gold frame marks the leader. |
| `/t` | Manage your team, invitations, chat and treasury. |
| `/history` | Review your transactions since the update. |
| `/ma gui` | Manage accounts and teams with the `smpeconomy.admin` permission. |

### Compatibility

Targets Paper 1.21 through 26.4.1. Startup checks covered 1.21, 1.21.11, 26.3 and 26.4.1 beta. The optional client pack includes five animated cash designs, 16 team symbols, menu controls and money sounds.

Use [Issues](https://github.com/Busuchanistaken/Money-SMP/issues) for bugs. Include the plugin version, Paper build and steps to reproduce. Remove private player information before sharing logs.
