# Configuration
There is simple config.yml and in this config is included all settings.

* announcement is for admins notification
* deny_message is showed on screen when server denied connection for player who connect from blocked country.
* blockList is for blocking countries you can do this from game or console with command /country add <iso_code> or remove <iso_code>

```YAML
CountryBlocker:
  announcement: "<hover:show_text:\"<blue>CountryBlocker: <white><user>\n<gray>IPAddress: <gold><ip>\n<dark_green>Country: <white><country>\n<gold>Time: <white><time>\"><gray>User <user> trying connect on this server from <country>"
  deny_message: "<gray>Your country <yellow><connected_country> <gray>was blocked on this server !"
  blockList:
    - RU
```