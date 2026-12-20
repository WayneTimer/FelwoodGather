# FelwoodGather

FelwoodGather helps you and your team mate with felwood fruit gathering, location and timer management. Whipper Root Tuber, Windblossom berries, Songflower, and Night Dragon's Breath are available. This addon's main purpose is the timer management for each objects easily.

# Supported client

This repository supports **World of Warcraft: Forever** only (interface `16001`, Mainline 12.x / camelot UI codebase, Lua 5.1). Older game clients are not supported.

# Original creator
[nor3](https://wow.curseforge.com/addons/project-1384/)     
[nor3](https://wow.curseforge.com/addons/project-2235/)

# Showcase
![](https://legacy.curseforge.com/media/images/2/164/felwoodgather-world-map-view.jpg)![](https://legacy.curseforge.com/media/images/2/165/felwoodgather-minimap-support.jpg)

# WoW Forever notes

This fork targets `World of Warcraft: Forever` (无限, interface `16001`). Adaptations for this client:

* Both `.toc` files declare `## Interface: 16001`.
* World map hooks: `WORLD_MAP_UPDATE` / `CLOSE_WORLD_MAP` are replaced by `WorldMapFrame` `OnShow` / `OnHide` hooks, and the world map overlay is attached to `WorldMapFrame:GetCanvas()`. Configuration initialisation moved from `VARIABLES_LOADED` to `PLAYER_LOGIN`, and the `FWG` addon message prefix is registered with `C_ChatInfo.RegisterAddonMessagePrefix`.
* Current client APIs are used: `:IsMouseOver()` instead of `MouseIsOver`, `C_UnitAuras.GetPlayerAuraBySpellID` / `C_UnitAuras.GetAuraDataByIndex` instead of `UnitAura`; the removed `LE_PARTY_CATEGORY_HOME`, `UNKNOWNOBJECT` and `TOOLTIP_DEFAULT_*` globals are no longer used.
* Secret-value (`issecretvalue` / `canaccessvalue`) guards cover unit names, classes, unit comparisons, aura data and chat payloads, and chat/addon-message sending respects the client's lockdown state.
* Minimap POIs are positioned relative to the `Minimap` frame instead of the old hard-coded `MinimapCluster` offsets, and the menu no longer relies on the removed `UIDROPDOWNMENU_MENU_VALUE` / `UIDROPDOWNMENU_MENU_LEVEL` globals.
* Options frames use `InterfaceOptionsCheckButtonTemplate` / `UIPanelButtonTemplate` and inherit `BackdropTemplate`; `FelwoodMainTemplate` is a plain `Button` instead of `ActionButtonTemplate`.
* Keybindings no longer depend on the removed `keystate` global.

`FuBar_FwgFu` is kept in this repository for reference only and is not supported on WoW Forever: it still requires the legacy `Ace` / `FuBar` libraries (not part of this repository), which are not available for this client. The main `FelwoodGather` addon has no external dependencies.

# Changelog
* 0.9.11: Added WoW Forever (interface 16001) support. Only WoW Forever is supported now.
* Changed announce format to show coords

This fork is based on `FelwoodGather 0.98` & `FuBar_FwgFu 0.10`.

# Installation
Copy the `FelwoodGather` folder into `World of Warcraft\Interface\AddOns`.

# Detailed description
Feature   
* Present landmark of Whipper Root Tuber, Windblossom berries, and Night Dragon's Breath with their icons, on world detail map.   
* After you got the fruit, display estimate timer on landmark label.    
* Highlighten the next spawn timer label.   
* Start timer automatically when you got the fruit.   
* Notify you with sound before the fruit respawn. default ETA 5min and 1min(configurable).
* Exchange timer with your team mate.
* Reset/announce/share/start/clear the timer from popup menu.
* Original minimap window.
Usage
Drop the `FelwoodGather` folder into `Interface/AddOns`. No required dependencies. You can see the information on felwood map window.

Commands
slash command is /fwg or /felwoodgather. following subcommands available.

* /fwg share
 If you want to share the timer you have with your rosters, type this.
* /fwg config
 Toggle Configuration window.
* /fwg count
 Countdown caller. Do not monopoly the objects. keep window open and pick up together.
* /fwg map
 Toggle FelwoodGather map window
* /fwg reset 
 Reset FelwoodGather map position
* /fwg minimap
 Toggle minimap icons
Configuration window
You can customize 
* Accept timer: If unchecked, your timer does not update by group rosters.
* Share timer: send timer to your rosters when you loot.
* Show Minimap Icons: If checked, show fruits icons on your minimap.
* Minimap updtate interval: interval of update minimap icon info.
* Notify: If checked, you will get notification with sound effect.
* Notification 1/2: Time that will notify.
* Transparency: Icon and label setting on worldmap.
* Icon size: scale for icon on worldmap.
Also, you can customize map window from right click menu from minimap title bar area.
* Transparency: Transparency of minimap window.
* Scale: Scale of minimap window.
Menu  
Click the fruit icon. You can Reset / announce / share / start / clear the timer. "mark as depop" marks the object which has being despawn. Right click minimap title bar. You can lock/configration minimap/share the timer.

Bindings  
You can key binding following functions. Toggle Config Window - Same as /fwg config Countdown call - Same as /fwg count

Timers  
You will see the timer on world map. ETA > notification 1 - green label notification 2

FuBar - FwgFu (FelwoodGatherFu) is a legacy FuBar plugin included in this repository for reference only. FuBar is not available on WoW Forever, so it is not supported here.
