Version 15.7.3
```yaml
##########################################
#                                        #
#          Custom Join Messages          #
#              by Insprill               #
#                                        #
##########################################
#
date-format: MM/dd/yyyy
#
First-Join:
  Public:
    Enabled: true
    Permission-Based: false
    # Delay in milliseconds before message is sent
    # Use this if things like nicknames aren't loading in time
    MessageDelay: 0
    Broadcast-To-Console: true
    RadiusMessage:
      Enabled: false
      # Only use whole numbers!!!
      Range: 100
  Private:
    Enabled: true
    Permission-Based: false
    # Delay in ticks before message is sent
    # Use this if things like nicknames aren't loading in time
    MessageDelay: 0
#
#
Join:
  Chat:
    Public:
      Enabled: true
      Permission-Based: false
      # Delay in milliseconds before message is sent
      # Use this if things like nicknames aren't loading in time
      MessageDelay: 0
      Broadcast-To-Console: true
      RadiusMessage:
        Enabled: false
        # Only use whole numbers!!!
        Range: 100
    Private:
      Enabled: true
      Permission-Based: false
      # Delay in ticks before message is sent
      # Use this if things like nicknames aren't loading in time
      MessageDelay: 0
  Title:
    Enabled: true
  Actionbar:
    Enabled: true
#
#
Quit:
  Public:
    Enabled: true
    Permission-Based: false
    # Delay in milliseconds before message is sent
    MessageDelay: 0
    Broadcast-To-Console: true
    RadiusMessage:
      Enabled: false
      # Only use whole numbers!!!
      Range: 100
#
#
#
# This is used to store whether each player has certain messages turned on or off.
# Choose between 'YAML' and 'MySQL'.
#
Storage-Type: 'YAML'
#
# This is only used if Storage-Type is set to MySQL
MySQL:
  Host: "localhost"
  Port: "3306"
  Database: "cjm"
  Username: "root"
  Password: ""
  autoReconnect: true
  #
  #
  # DO NOT TOUCH THESE IF YOU DON'T KNOW WHAT YOU'RE DOING!!!
  #
  #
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
#
#
DisableUpdateChecker: false
#
# Enable this if you are getting blank messages when joining/ leaving. Requires a server restart to apply.
Empty-Message-Fix: false
#
# DO NOT TOUCH!!
version: "1"