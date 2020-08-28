Version 15.2.0
```yaml
# Default Placeholders:
#
# %name% -> Players Name
# %displayname% -> Players Display Name     NOTE: If using essentials, you need to download the Player expansion for PAPI and use %player_displayname% to get players nicknames!
# %prefix% -> Players Prefix
# %suffix% -> Players Suffix
# %joinamount% -> The amount of players who have joined
#
# All placeholders from PlaceholderAPI can be used in all messages
#
# To add multiple lines, just add to the message lists.
# For random messages, add another number with more messages, like this:
#
#   Public:
#     1:
#       - '&a%name% &7has joined!'
#       - '&7say hi!'
#     2:
#       - '&a%name% &7has joined the server!'
#
#
# All messages support JSON!
#
# You can use https://minecraft.tools/en/tellraw.php to create JSON messages, just remember
# YOU NEED TO ADD A BACKSLASH ( \ ) IN FRONT OF ALL DOUBLE QUOTES EXCEPT FOR THE THE FIRST AND LAST ONES!
# Also make sure you are using double quotes to surround the message
#
# Here is a pre-made first join message to help you get started (1.16) :)
# - " {\"text\":\"&a%name% &7has joined the server for the first time!\",\"clickEvent\":{\"action\":\"open_url\",\"value\":\"https://namemc.com/profile/%name%\"},\"hoverEvent\":{\"action\":\"show_text\",\"value\":\"&8(&a#%joinamount%&8)\"}}"
#
#
Prefix: '&8[&2Custom Join Messages&8] '
#
#
First-Join:
  Public:
    1:
      - '&a%name% &7has joined the server for the first time! &8(&a#%joinamount%&8)'
  Private:
    1:
      - '&7Welcome to our server, &8%name%!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like. The permission nodes must
    # follow this format: "cjm.something" or "cjm.something.else".
    # If a player has multiple permissions, only the one with the highest number will be sent.
    1:
      Permission: cjm.group1
      Public:
        1:
          - '&a%name% &7has joined the server for the first time! &8(&a#%joinamount%&8)'
      Private:
        1:
          - '&7Welcome to our server, &8%name%!'
#
#
Join:
  Public:
    1:
      - '&a%name% &7has joined!'
  Private:
    1:
      - '&7Welcome back, &8%name%&7!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like. The permission nodes must
    # follow this format: "cjm.something" or "cjm.something.else".
    # If a player has multiple permissions, only the one with the highest number will be sent.
    1:
      Permission: cjm.group1
      Public:
        1:
          - '&a%name% &7has joined!'
      Private:
        1:
          - '&7Welcome back, &8%name%&7!'
#
#
Quit:
  Public:
    1:
      - '&a%name% &7has left!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like. The permission nodes must
    # follow this format: "cjm.something" or "cjm.something.else".
    # If a player has multiple permissions, only the one with the highest number will be sent.
    1:
      Permission: cjm.group1
      Public:
        1:
          - '&a%name% &7has left!'
#
#
Commands:
  No-Permission: '&cYou do not have permission to use this command!'
  joinmessage:
    Enable: '&aYou have &2enabled &ajoin messages!'
    Disable: '&aYou have &cdisabled &ajoin messages!'
    Already-Enabled: '&cYou already have join messages enabled!'
    Already-Disabled: '&cYou already have join messages disabled!'
  quitmessage:
    Enable: '&aYou have &2enabled &aquit messages!'
    Disable: '&aYou have &cdisabled &aquit messages!'
    Already-Enabled: '&cYou already have quit messages enabled!'
    Already-Disabled: '&cYou already have quit messages disabled!'