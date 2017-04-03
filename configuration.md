Chat UI has a minimal amount of configuration.
 
# Configuration File

The configuration file is located in `./config/chatui.conf`

A completely fresh copy of the config looks like the following:
```
features {
    "chatui:chatgroup" {
        config {}
        enabled=true
    }
    "chatui:privmsg" {
        config {}
        enabled=true
    }
}
interface-enabled=true
player-settings {
}
```

The `features` section defines configuration for features registered to Chat UI. This includes any other plugins that add features to Chat UI.

Each feature has it's own subsection with the key being the plugin ID and feature ID.  
Features can be enabled or disabled with the `enabled` key.

`interface-enabled` sets whether the front-facing interface for Chat UI should be enabled for players. By default, this is set to `true`. A plugin may utilize Chat UI in some way that requires or recommends the server admin to install Chat UI. However, if the admin doesn't want Chat UI's somewhat intrusive modifications to chat, they can disable it. Plugins that use Chat UI can still show interfaces to the player, but as an "overlay" i.e. temporarily suspend normal chat while the overlay is shown.  
Of course, if the plugin's Chat UI integration was to add something to the main interface, then disabling Chat UI will also disable that plugin's integration.

Note: Changing `interface-enabled` requires a restart of the server.


`player-settings` store the settings for each player, indexed by their UUID.

# Permissions
The following permissions are defined by Chat UI:

|Permission|Description|
|----------|-----------|
|chatui.admin.config|Allow this subject the ability to view the server config. Note: granting this permission also grants the subject all sub-permissions. They will need to be explicitly denied if not desired|
|chatui.admin.config.add|Ability to add new values to the server config|
|chatui.admin.config.delete|Ability to delete values from the server config|
|chatui.admin.config.edit|Ability to edit values in the server config|
|chatui.admin.group.create|Ability to create chat groups|
|chatui.admin.group.delete|Ability to delete chat groups|
|chatui.admin.permissions|Ability to use the permissions manager. Note that Chat UI has PEX integration, so if you have PEX, the player will also need permission to use PEX's commands|
|chatui.admin.player.ban|Ability to ban players from the player list tab|
|chatui.admin.player.kick|Ability to kick players from the player list tab|


# bStats
Since Chat UI comes packaged with [bStats](https://bstats.org/), it's worth mentioning that bStats' configuration file is located in `./config/bStats/config.conf`.

Default bStats config:
```
enabled=true
logFailedRequests=false
serverUuid= # some random value here
```
By default bStats will start itself enabled. If you don't wish for bStats to be enabled, make sure to set `enabled=false` in the config file before it loads.
