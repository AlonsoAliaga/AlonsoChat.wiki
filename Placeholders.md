# Placeholders
Available placeholders for PlaceholdersAPI.
### %alonsochat_developer%
+ Returns plugin developer.\
**Example:** AlonsoAliaga
### %alonsochat_version%
+ Returns plugin version.\
**Example:** 0.1-BETA
### %alonsochat_format_identifier%
+ Returns format identifier for the player based on permissions.\
**Example:** `owner` or `none` (if none is selected)\
⚠️ Warning: This shouldn't be used to display it for players. Only developers.
### %alonsochat_restoreall_PLACEHOLDER% (Placeholder without brackets)
+ Returns the original string before colors were parsed. HEX colors are included.\
**Example:** %alonsochat_restoreall_vault_prefix% returns `§f§lModerator` then it will convert it to `&f&lModerator`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsochat_restorehex_PLACEHOLDER% (Placeholder without brackets)
+ Returns the original string before HEX colors were parsed.\
This was added to allow you to use hex messages/placeholders from different plugins.\
**Example:** %alonsochat_restorehex_vault_prefix% returns `§x§a§b§c§d§e§fADMIN` then it will convert it to `&#abcdefADMIN`\
⚠️ This is extremely useful if a placeholder you have make weird things with hex colors.