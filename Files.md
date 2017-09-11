## CoinFlip files
The default files
*** 

* [Config file](#config-file-top)
* [Messages file](#messages-file-top)

### Config file [(top)](#coinflip-files)
```
# Material names can be found at https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
# inventory titles cannot be the same

inventories:
  players:
    title: "&8CoinFlip <> Players"
    items:
      create-game:
        material: NAME_TAG
        damage: 0
        name: "&b&lCreate a game"
        lore:
        - "&7Click to create a game"
      stats:
        material: SKULL_ITEM
        damage: 0
        skull-owner: "%player%"
        name: "&b&lStats"
        lore:
        - " "
        - "&7Wins: &l%wins%"
        - "&7Loses: &l%loses%"
        - "&7Games Played: &l%games-played%"
  game:
    title: "&8CoinFlip <> Game"
   
settings:
   enabled-worlds:
   - world
   database:
      enabled: false
      host: localhost
      port: 3306
      database: database
      user: root
      password: password
```

### Messages file [(top)](#coinflip-files)
```
no-permission: "&cNo permission"
insufficient-arguments: "&cInsufficient arguments"
command-not-found: "&cThis command cannot be found"
player-not-found: "&cPlayer %target% not found"
world-not-enabled: "&cThis world is not enabled"
created-game: "&aYou have created a game"
placed-bet: "&aYou have placed your bet"
won-game: "&aYou won the game!"
lost-game: "&cYou lost the game!"
game-started: "&aGame has started"
type-your-bet: "&aPlease type your bet amount"
must-be-a-number: "&cThis must be a number"
already-active-game: "&cYou already have an active game"
not-enough-money: "&cYou have insufficient funds for this bet"
own-game: "&cYou can't play against yourself"
player-won: "&a%target% won the game"
nobody-won: "&cNobody won the game"
```