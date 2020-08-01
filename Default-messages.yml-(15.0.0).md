```yaml
# Default Placeholders:
# %name% -> Players Name
# %displayname% -> Players Display Name
# %prefix% -> Players Prefix
# %suffix% -> Players Suffix
# %joinamount% -> The amount of players who have joined
#
# To add multiple lines, use "\n"
# For random messages, just add to the list and the plugin will pick one
#
#
# This doesn't apply to reload
Prefix: '&8[&2Custom Join Messages&8] '
#
#
First-Join:
  Public:
    - '&a%name% &7has joined the server for the first time! &8(&a#%joinamount%&8)'
  Private:
    - '&7Welcome to our server, &8%name%!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like with any names (as long as the name follows Bukkits permission formats).
    # If you use different messages for different ranks, and those ranks parent off each other, you will
    # need to deny the lower permissions or else they will all get sent.
    1:
      Permission: cjm.group1
      Public:
        - '&a%name% &7has joined the server for the first time! &8(&a#%joinamount%&8)'
      Private:
        - '&7Welcome to our server, &8%name%!'

Join:
  Public:
    - '&a%name% &7has joined!'
  Private:
    - '&7Welcome back, &8%name%&7!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like with any names (as long as the name follows Bukkits permission formats).
    # If you use different messages for different ranks, and those ranks parent off each other, you will
    # need to deny the lower permissions or else they will all get sent.
    1:
      Permission: cjm.group1
      Public:
        - '&a%name% &7has joined!'
      Private:
        - '&7Welcome back, &8%name%&7!'

Quit:
  Public:
    - '&a%name% &7has left!'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like with any names (as long as the name follows Bukkits permission formats).
    # If you use different messages for different ranks, and those ranks parent off each other, you will
    # need to deny the lower permissions or else they will all get sent.
    1:
      Permission: cjm.group1
      Public:
        - '&a%name% &7has left!'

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