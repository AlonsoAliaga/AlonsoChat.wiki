> [!WARNING]
> **Since v0.2-BETA the plugin [AlonsoLib](https://alonsoaliaga.com/AlonsoLib) is no longer required when using PaperMC!**\
> ⚠️ **The version 0.1-BETA requires [AlonsoLib](https://alonsoaliaga.com/AlonsoLib) installed.** ⚠️\
> ⚠️ **Using Spigot or Paper older than 1.16.5 requires [AlonsoLib](https://alonsoaliaga.com/AlonsoLib) installed.** ⚠️

> [!IMPORTANT]
> Test our new format generator powered by Gemini using AI 💡\
> ➡️➡️➡️ [https://alonsoaliaga.com/AlonsoChat-Generator](https://alonsoaliaga.com/AlonsoChat-Generator) ⬅️⬅️⬅️\
> It has been trained by our Team to be able to give you a working format for your server!
> 
> _⚠️ Make sure you test the result in your test server. Don't add it to your server without testing._

# Creating a new format 🆕
To create new format simply follow comments.

:warning: In the following example we are using placeholders from [AlonsoLevels](https://alonsoaliaga.com/AlonsoLevels) and [AlonsoLeagues](https://alonsoaliaga.com/AlonsoLeagues)!
```yaml
Formats: #This is the main section, you don't need to create it.
  #This identifier can be anything you want. You can only use letters and lowercase. MUST BE UNIQUE!
  mynewformat:
    Permission: "alonsochat.format.mynewformatpermission"
    #This are the parts of the format. You can make only one part with plain text.
    #However, if you want hover text, click actions and more, you need to create them here. One part per action.
    Parts: #This of course must be "Parts"
      #This is an example of the prefix for shout when range chat is enabled.
      shout:
        #This option makes it only appear IF the message is a shout (If Range-chat is enabled and a shout is sent)
        Is-only-shout: true
        Text: "&6[SHOUT] "
        Hover:
          - "&eThis message is a global message!"
      rank: #You can name this identifier as you wish, must be unique. Recommended to use a name related to the content.
        #Text of the part, this is required in all parts.
        #PlaceholderAPI is available in all fields for text, value and hover.
        #Native placeholders are also available:
        # {PLAYER} - Player name.
        Text: "&4%vault_prefix%"
        #Section required if you want hover text.
        Hover:
        - "&eThis is the owner of the network!"
        Click:
          Type: "OPEN_URL"
          Value: "https://alonsoaliaga.com/AlonsoChat"
      player:
        Text: "&4{PLAYER}"
        Hover:
        - "%vault_prefix% {PLAYER}"
        - "&7Level: &8%alonsolevels_colored_level_format%"
        - "&7Experience: &e%alonsolevels_experience%"
        - "&7League: &e%alonsoleagues_league_display%"
        - "&7League points: &a%alonsoleagues_points%"
        - "&7Money: &a%vault_eco_balance% ⛃"
        #Click types available are:
        # OPEN_URL - Opens url
        # RUN_COMMAND - Run command as player (Must start with slash)
        # SUGGEST_COMMAND - Suggest command in player chat box (Must start with slash)
        # CHAT - Send message as player
        # SUGGEST_CHAT - Suggest text in player chat box
        # COPY_TO_CLIPBOARD - Copy to clipboard (Available in newer versions ONLY)
        Click:
          Type: "OPEN_URL"
          Value: "https://alonsoaliaga.com/discord"
      suffix:
        Text: "%vault_suffix%"
        Hover:
        - "&cClick to purchase cool tags!"
        Click:
          Type: "OPEN_URL"
          Value: "https://alonsoaliaga.com/plugins"
       #This is an example of how to make a clickable part showing AlonsoTag (with hex support)
       #which opens the tags menu when player clicks on it. Useful to advertise shops.
#      suffix-tag:
#        Text: "%alonsochat_restorehex_alonsotags_tag_chat%"
#        Hover:
#        - "&eClick to open tags menu!"
#        Click:
#          Type: "RUN_COMMAND"
#          Value: "/alonsotags"
      twopoints:
        Text: "&7: "
      #Placeholder {MESSAGE} will be replaced with the message being sent.
      #PlaceholderAPI will NOT be replaced in message content, only in format parts.
      message:
        Text: "&6{MESSAGE}"
        #This is optional to "force" the text to be in gradient. It is not required. Might conflict with other colors.
        Gradient-data:
          #Recommended to leave this option enabled or the message might look really weird!
          Remove-formatting: true
          Colors: "&e-&6"
          Additional: "&l"
```

# Reload configuration 🔃
After modifying the format as your wish, run `/alonsochat reload` to reload all formats.

# Test your format 👑
Since OP players have all permissions (same with ranks with * permission), you can test the\
format by moving it (temporarily) above all other formats so you can test it as operator.\
You can also give yourself the permission for specific format and remove all permission.

# Special tags 🎴
> [!IMPORTANT]
> The following flags are only available for PaperMC, not Spigot.\
> And only for parts that does not contain `{MESSAGE}` placeholder.

## Head tag (Since PaperMC 1.21.9 / Adventure v4.25.0 🔰)
This tag will display a head with texture.
> [!NOTE]
> **Format:** `<tag:head:[identifier][:overlay]>`

`[identifier]` is the target player name. Can be replaced with {PLAYER} for sender name. (Supports name|uuid|texture)\
`[overlay]` is whether or not the head layer should be displayed. (The top skin from head part)

> **Example:** `<tag:head:{PLAYER}>` or `<tag:head:AlonsoAliaga:true>`

## Sprite tag (Since PaperMC 1.21.9 / Adventure v4.25.0 🔰)
> [!NOTE]
> **Format:** `<tag:sprite:[atlas]:[sprite]>`

`[atlas]` is the atlas to use, e.g. minecraft:blocks.\
`[sprite]` is the sprite to use, e.g. item/emerald.\
<sup>_Extracted from Adventure documentation._</sup>

> **Example:** `<tag:sprite:blocks:block/stone>` or `<tag:sprite:\"minecraft:items\":item/emerald>`