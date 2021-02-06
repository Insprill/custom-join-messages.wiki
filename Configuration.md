# Messages.yml
***
## Multi-line messages
To create chat messages with multiple lines, simply add more lines to the list in the `messages.yml`.
Here is an example:
```YAML
Messages:
  1:
    - '&a%name% &7has joined!'
    - '&7Say hello to them :)'
```

<br>
<br>

## Centering messages
To center a message, simply put `<center>` at the beginning of the line. This only works on chat messages.
Here is an example:
```yaml
Messages:
  1:
    - '<center>&a%name% &7has joined!'
```

<br>
<br>

## JSON messages
Using JSON messages in CJM is very simple. To create a JSON message, you can head over to [this website](https://minecraft.tools/en/tellraw.php) to create a JSON message (hover, click, suggested commands, etc). Then, to send them, take the JSON part of the command you generated at the site above, and put it in single quotes (these: `'`). Then, just set the message to it! JSON messages only work for chat messages. If you combine regular messages & JSON messages into the same section, the regular messages will be sent first no matter the order in the list. This is due to how JSON messages are sent. If you want them to stay in order, You'll have to make the other messages JSON as well. This can be done as simple as `{"text":"&aYour message here!"}`.
Example:
```YAML
Messages:
  1:
    - '{"text":"&a%name% &7has joined the server for the first time!","clickEvent":{"action":"open_url","value":"https://namemc.com/profile/%name%"},"hoverEvent":{"action":"show_text","value":"&8(&a#%uniquejoins%&8)"}}'
```

<br>
<br>

## Random messages
To use random messages, simply add more messages under the `Messages` section in the messages.yml file. 
Here is an example:
```YAML
Messages:
  1:
    - '&a%name% &7has left!'
  2:
    - '&a%name% &7has left the server!'
```

<br>
<br>

## Messages per-permission
CJM allows you to send different messages depending on a player's permission. (`cjm.default` does not need to be granted for messages to be sent)
Here is an example:
```YAML
1:
  Permission: cjm.vip
  Messages:
    1:
      - '&a%name% &7has joined!'
2:
  Permission: cjm.vipplus
  Messages:
    1:
      - '&b%name% &7has joined! Say hello :)'
```
In this example, if a player has `cjm.vip`, then the first message will be sent. If they have `cjm.vipplus`, the second will be sent. If they have both permissions, the one with the higher number will be sent, in this case, `&b%name% &7has joined! Say hello :)`

<br>
<br>

## Placeholders
### Using placeholders in CJM
Placeholders are very easy to use in CJM. All messages fully support [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) as well! Please make sure to use internal placeholders over PAPI ones if possible.

- %name% - Players name
- %displayname% - Players display name
- %prefix% - Players Prefix (requires Vault)
- %suffix% - Players Suffix (requires Vault)
- %uniquejoins% - Amount of players who have joined the server

### Using CJM's placeholders in other plugins
You can also use CJM's placeholders in other plugins via PlaceholderAPI! The following placeholders are supported.
- %cjm_player_name% - Players name
- %cjm_player_displayname% - Players display name
- %cjm_player_prefix% - Players Prefix (requires Vault)
- %cjm_player_suffix% - Players Suffix (requires Vault)
- %cjm_uniquejoins% - Amount of players who have joined the server

<br>
<br>
<br>

# Config.yml
***
## Message delay
CJM allows you to set a fixed delay between an action, and the messages being sent. This is useful if another plugin needs to load data for say placeholders before the message is sent. This value is in milliseconds.
Example:
```YAML
Join:
  ...
  Delay: 500
```
This will delay the join message being sent by 500 milliseconds.

<br>
<br>

## Radius messages
CJM also allows messages to only be sent within a radius of a player who joined/ left.
Example:
```YAML
Join:
...
  Radius:
    Enabled: true
    Range: 100.0
```
In this example, join messages will only be sent to players within 100 blocks of the player who joined. The highest the range can be is 1.7*10^308.

<br>
<br>

## Storage
CJM supports 2 types of storage, `YAML` and `MySQL`. Storage is used to store whether players have messages on or off.
MySQL can be used so that toggling messages are synced across all servers in your network, instead of being per-server.

<br>
<br>

## Empty message fix
Enabling `Empty-Message-Fix` in the config should only be done if empty lines are being sent along with messages.

