# Overview

----
- [Player Commands](#player-commands)
  - [`/economy`](#economy)
  - [`/economy help`](#economy-help)
  - [`/economy balance <player>`](#economy-balance-player)
  - [`/economy send <player> <amount>`](#economy-send-player-amount)

- [Admin Commands](#admin-commands)
  - [`/aeconomy help`](#aeconomy-help)
  - [`/aeconomy set <player> <amount>`](#aeconomy-set-player-amount)
  - [`/aeconomy add <player> <amount>`](#aeconomy-add-player-amount)
  - [`/aeconomy remove <player> <amount>`](#aeconomy-remove-player-amount)

----
# Player Commands
These commands are intended to be used by players. <br>
Player needs to have permission `economy.use` to use any of these.

----
#### `/economy`
**Permission**: <br>
economy.use

**Description**: <br>
Shows current amount of player's balance.

**Example**: <br>
`/economy`

----
#### `/economy help`
**Permission**: <br>
economy.help

**Description**: <br>
Shows configured help message.

**Example**: <br>
`/economy help`

----
#### `/economy balance <player>`
**Permission**: <br>
economy.balance

**Description**: <br>
Shows current amount of selected player's balance.

**Arguments**: <br>
`<player>` - Player of which balance will be shown.

**Example**: <br>
`/economy balance 9hx`

----
#### `/economy send <player> <amount>`
**Permission**: <br>
economy.send

**Description**: <br>
Sends selected amount of money to player.

**Arguments**: <br>
`<player>` - Player, which will receive the money.
`<amount>` - Amount of money that will be send.

**Example**: <br>
`/economy send 9hx 31337`

----
# Admin Commands
These commands are intended to be used by admins. <br>
Player needs to have permission `aeconomy.use` to use any of these.

----
#### `/aeconomy help`
**Permission**: <br>
aeconomy.help

**Description**: <br>
Shows configured admin help message to player.

**Example**: <br>
`/aeconomy help`

----
#### `/aeconomy set <player> <amount>`
**Permission**: <br>
aeconomy.set

**Description**: <br>
Set's balance of selected player to desired amount.

**Arguments**: <br>
`<player>` - Player which balance will be set.
`<amount>` - Amount of player's new balance.

**Example**: <br>
`/aeconomy set 9hx 42`

----
#### `/aeconomy add <player> <amount>`
**Permission**: <br>
aeconomy.add

**Description**: <br>
Adds selected amount of money to player's balance.

**Arguments**: <br>
`<player>` - Player which will receive the money.
`<amount>` - Amount of money which will be added to player's balance.

**Example**: <br>
`/aeconomy add 9hx 10`

----
#### `/aeconomy remove <player> <amount>`
**Permission**: <br>
aeconomy.remove

**Description**: <br>
Removes selected amount of money from player's balance.

**Arguments**: <br>
`<player>` - Player whos money will be removed.
`<amount>` - Amount of money which will be removed from player's balance.

**Example**: <br>
`/aeconomy remove 9hx 10`