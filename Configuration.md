config.yml:

discord:
  # The ID of your Discord Server (Right-click Server icon -> Copy ID)
  guild-id: "123456789012345678"
  
  # The Voice Channel ID where players are moved TO (The "Proximity" channel)
  near-channel-id: "987654321098765432"

proximity:
  # Distance in blocks to trigger voice connection
  range: 15
  
  # How often to scan (in ticks). 20 ticks = 1 second.
  # Lower = Faster detection but more CPU usage.
  scan-interval-ticks: 20

messages.yml:


prefix: "<gradient:blue:aqua>[Proxcord] </gradient>"


no-permission: "&cYou don't have permission!"


status-linked: "&aLinked"


status-unlinked: "&cNot Linked"
