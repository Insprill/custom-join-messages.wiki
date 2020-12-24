`config.yml` as of CJM version 16.0.0
```yaml
##########################################
#                                        #
#          Custom Join Messages          #
#              by Insprill               #
#                                        #
##########################################
#
# Messages only sent to everyone on the server.
Public:

  # Messages sent in the chat box.
  Chat:
    First-Join:
      Enabled: true
      Delay: 0
      Broadcast-To-Console: true
      Radius:
        Enabled: false
        Range: 100.0
    Join:
      Enabled: true
      Delay: 0
      Broadcast-To-Console: true
      Radius:
        Enabled: false
        Range: 100.0
    Quit:
      Enabled: true
      Delay: 0
      Broadcast-To-Console: true
      Radius:
        Enabled: false
        Range: 100.0

  # Messages sent as a title (middle of screen).
  Title:
    First-Join:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0
    Join:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0
    Quit:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0

  # Messages sent as an actionbar message (right above hot bar).
  ActionBar:
    First-Join:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0
    Join:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0
    Quit:
      Enabled: false
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0


# Messages only sent to the person who joined.
Private:

  # Messages sent in the chat box.
  Chat:
    First-Join:
      Enabled: true
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0
    Join:
      Enabled: true
      Delay: 0
      Radius:
        Enabled: false
        Range: 100.0

  # Messages sent as a title (middle of screen).
  Title:
    First-Join:
      Enabled: false
      Delay: 0
    Join:
      Enabled: false
      Delay: 0

  # Messages sent as an actionbar message (right above hot bar).
  ActionBar:
    First-Join:
      Enabled: false
      Delay: 0
    Join:
      Enabled: false
      Delay: 0


date-format: MM/dd/yyyy
Remove-Whitespace-Before-Console-Messages: true


# This is used to store whether each player has certain messages turned on or off.
# Choose between 'YAML' and 'MySQL'.

Storage-Type: 'YAML'

# This is only used if Storage-Type is set to MySQL
MySQL:
  Host: "localhost"
  Port: "3306"
  Database: "cjm"
  Username: "root"
  Password: ""
  autoReconnect: true


  # DO NOT TOUCH THESE IF YOU DON'T KNOW WHAT YOU'RE DOING!!!


  # Use SSL when communicating with the server (true/false).
  useSLL: true
  # If "useSSL" is set to "true", should the driver verify the server's certificate?
  verifyServerCertificate: false
  # Maximum number of reconnects to attempt if autoReconnect is true, default is '5'.
  maxReconnects: 5
  # If autoReconnect is enabled, the initial time to wait between re-connect attempts (in seconds, defaults to '3').
  initialTimeout: 3
  # Use zlib compression when communicating with the server (true/false)? Defaults to 'false'.
  useCompression: false

DisableUpdateChecker: true

# Fixes blank messages being sent. Only enable if blank messages are being sent when a player joins/ leaves.
# Only applies after a full server restart.
Empty-Message-Fix: false

# DO NOT TOUCH!!!
version: "2.0.0"