```yaml
# Default Placeholders:
# %displayname% -> Players Display Name
# %name% -> Players Name
# %prefix% -> Players Prefix
# %suffix% -> Players Suffix
# %joinamount% -> The amount of players who have joined
#
# To add multiple lines, use "\n"
# For random messages, just add to the list and the plugin will pick one
#
First-Join:
  Public:
    - '&a%name% &7has joined the server for the first time!'
  Private:
    - '&7Welcome to our server, %name%! &8(&a#%joinamount%&8)'
  # This is only used if you have "Permission-Based" set to true in the config.yml
  Permission-Based:
    # You can add as many permission groups as you'd like with any names (as long as the name follows Bukkits permission formats).
    # If you use different messages for different ranks, and those ranks parent off each other, you will
    # need to deny the lower permissions or else they will all get sent.
    1:
      Permission: cjm.group1
      Public:
        - '&a%name% &7has joined the server for the first time!'
      Private:
        - '&7Welcome to our server, %name%! &8(&a#%joinamount%&8)'

Join:
  Public:
    - '&a%name% &7has joined!'
  Private:
    - '&7Welcome back, %name%&7!'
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
        - '&7Welcome back, %name%&7!'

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