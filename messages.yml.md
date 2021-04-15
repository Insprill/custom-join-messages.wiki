`messages.yml` as of CJM version 16.0.2
```yaml
# Default Placeholders:
#
# %name% -> Players Name
# %displayname% -> Players Display Name
# %prefix% -> Players Prefix
# %suffix% -> Players Suffix
# %uniquejoins% -> The amount of players who have joined
#
# All placeholders from PlaceholderAPI can be used in all messages
#
# To add multiple lines, just add to the message lists.
# For random messages, add another number with more messages under the 'Messages' section.
#
# If the permission is set to 'cjm.default' you don't need to give players that permission. it will work for everyone even if you deny it.
#
# To center a message in the chatbox, simply put '<center>' at the beginning of the message.
#
# All chat messages support JSON!
# You can use https://minecraft.tools/en/tellraw.php to create JSON messages.
# just remember to surround the JSON part with ( ' ' ).
#
# If you combine regular messages & JSON messages into the same
# section, the regular messages will be sent first no matter the order in the list. This is
# due to how JSON messages are sent. If you want them to stay in order, You'll
# have to make the other messages JSON as well.
# This can be done as simple as '{"text":"&aYour message here!"}'

Prefix: '&8[&2Custom Join Messages&8] '

Public:
  Chat:
    First-Join:
      1:
        Permission: cjm.default
        Messages:
          1:
            - '{"text":"&a%name% &7has joined the server for the first time!","clickEvent":{"action":"open_url","value":"https://namemc.com/profile/%name%"},"hoverEvent":{"action":"show_text","value":"&8(&a#%uniquejoins%&8)"}}'
    Join:
      1:
        Permission: cjm.default
        Messages:
          1:
            - '&a%name% &7has joined!'
    Quit:
      1:
        Permission: cjm.default
        Messages:
          1:
            - '&a%name% &7has left!'

  # 'Fade-In', 'Stay' & 'Fade-Out' values only work on 1.10+.
  Title:
    First-Join:
      1:
        Permission: cjm.default
        Title: ''
        SubTitle: ''
        Fade-In: 2
        Stay: 40
        Fade-Out: 2
    Join:
      1:
        Permission: cjm.default
        Title: ''
        SubTitle: ''
        Fade-In: 2
        Stay: 40
        Fade-Out: 2
    Quit:
      1:
        Permission: cjm.default
        Title: ''
        SubTitle: ''
        Fade-In: 2
        Stay: 40
        Fade-Out: 2

  # Doesn't work on 1.8.
  ActionBar:
    First-Join:
      1:
        Permission: cjm.default
        Message: '&7Welcome &a%name% &7to our server!'
    Join:
      2:
        Permission: cjm.default
        Message: '&a%name% &7has joined!'
    Quit:
      2:
        Permission: cjm.default
        Message: '&a%name% &7has left!'

# Messages only sent to the person who joined.
Private:
  Chat:
    First-Join:
      1:
        Permission: cjm.default
        Messages:
          1:
            - '&7Welcome to our server!'
    Join:
      1:
        Permission: cjm.default
        Messages:
          1:
            - '&7Welcome back!'

  # 'Fade-In', 'Stay' & 'Fade-Out' values only work on 1.10+.
  Title:
    First-Join:
      1:
        Permission: cjm.default
        Title: '&aWelcome!'
        SubTitle: ''
        Fade-In: 2
        Stay: 60
        Fade-Out: 2
    Join:
      1:
        Permission: cjm.default
        Title: '&2Welcome back!'
        SubTitle: ''
        Fade-In: 2
        Stay: 60
        Fade-Out: 2

  # Doesn't work on 1.8.
  ActionBar:
    First-Join:
      1:
        Permission: cjm.default
        Message: '&aWelcome to our server!'
    Join:
      2:
        Permission: cjm.default
        Message: '&2Welcome back!'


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

# DO NOT TOUCH!!!
version: "2.0.0"