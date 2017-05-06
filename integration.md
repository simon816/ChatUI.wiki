It is possible to integrate with Chat UI from other plugins.

There are two main types of integration: adding features or utilising the UI Component library.

# Creating Features

Features are pluggable modules that "install" themselves onto a player's chat view.  
They have their own config section in the [[config file|configuration#configuration-file]], and can be enabled or disabled by a server admin.

A feature is created by extending [`AbstractFeature`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/AbstractFeature.java).
It is then registered with [`ChatUI.instance().registerFeature(plugin, featureId, featureSupplier)`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/ChatUI.java#L141).  
The `featureSupplier` typically just invokes the constructor, it is used to lazy-load features so that disabled features never get constructed.

Features install themselves onto a `PlayerChatView` with [`onNewPlayerView`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/AbstractFeature.java#L20).  
Depending on the type of `PlayerChatView`, plugins may want to have different behaviour.

#### `ActivePlayerChatView`
If the given chat view is an instance of `ActivePlayerChatView`, the player has the full Chat UI interface enabled. (tabs, status bar, etc)

To add a button to the "new tab" page, call `getNewTab()` on the view to obtain the [`NewTab`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/tabs/NewTab.java) tab. Call `addButton(label, action)` to add a button. Typically a `LaunchTabAction` is used to replace the "new tab" tab with the given tab.

To manipulate tabs on an active view, call `getWindow()` to return an instance of [`Window`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/Window.java). With the window, tabs can be added, removed and switched to.

An active chat view also features a player list (one of the built in buttons in the new tab page). It is obtained by calling `getPlayerList()` on the view.  
The player list is a table of players, with plugin defined additional columns.

An additional column can be defined by implementing [`PlayerList.Addon`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/PlayerList.java#L37). An addon simply takes as argument a `Player` and returns a `Text` object which is shown in the associated column.  
Addons are added by calling [`addAddon`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/PlayerList.java#L144)

#### `DisabledChatView`
If a player has disabled Chat UI, their chat view will be an instance of `DisabledChatView`.

If the feature requires an active chat view to work, simply ignore players with a disabled view.  
If the feature supports non-graphical interaction, handle the fallback here.

#### `ExternalServiceView`
Not possible - a feature will never receive an instance of this view.

### Important note
If the Chat UI interface is disabled (`interface-enabled=false` in the [[config file|configuration#configuration-file]]), then features will not get loaded. If a plugin still wishes to add some functionally in this case, see below for using Chat UI in a standalone mode.

# Using Chat UI as a Library (Standalone)
Not all plugin integrations are designed to add new features to the interface. Chat UI can be used as a library to provide plugins with advanced chat capabilities.

Chat UI revolves around the [`PlayerChatView`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/PlayerChatView.java) to handle interaction and rendering of the chat.

In order to get a player's chat view, call [`ChatUI.getView(player)`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/ChatUI.java#L82).  

Side note: It's possible to call this when the Chat UI interface is enabled. The returned view will be and instance of `ActivePlayerChatView` or `DisabledChatView`. This can be called at any time (regardless of whether the integration is adds a feature or not), so plugins don't _have_ to be "features" to add functionality to the interface.

To check whether the Chat UI interface is enabled or not (`interface-enabled` config option), call [`ChatUI.instance().isServiceOnlyMode()`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/ChatUI.java#L137).
"Service only mode" means Chat UI is loaded as a service (for other plugins) and there is no visible interface to players.
`interface-enabled=false` means service mode, `interface-enabled=true` means not service mode.

When loaded in service mode, calling `getView` will always return an instance of [`ExternalServiceView`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/ExternalServiceView.java).

In this mode, plugins can show 'overlays' to a player's chat while the original chat gets buffered underneath.

To set the 'overlay' (a `TopWindow`) , call [`setWindow(window)`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/ExternalServiceView.java#L36) on the view.  
A [`TopWindow`](https://github.com/simon816/ChatUI/blob/master/src/main/java/com/simon816/chatui/TopWindow.java) is something that represents the entire chat window and also handles player interaction (e.g. text input).

To close the window and replay the buffered chat, call `setWindow(null)`.