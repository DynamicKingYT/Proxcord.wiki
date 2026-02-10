# 🔌 Developer API

Proxcord provides a robust API for developers to hook into the proximity system.

### 📦 Maven Dependency
(Coming soon to JitPack)

### 🎧 Events
Listen for when Proxcord successfully moves a player into the voice channel.

```java
import com.proxcord.free.api.events.ProxcordVoiceJoinEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class VoiceListener implements Listener {

    @EventHandler
    public void onVoiceJoin(ProxcordVoiceJoinEvent event) {
        // This code runs when a player is moved!
        String discordId = event.getDiscordId();
        event.getPlayer().sendMessage("You joined the voice chat!");
    }
}
📡 Proximity Check
Check if any players are near a target player.

Java
import com.proxcord.free.proximity.ProximityManager;
import java.util.Set;
import java.util.UUID;

// Returns a set of UUIDs of players standing near the target
Set<UUID> nearbyPlayers = ProximityManager.getNearby(player);

if (!nearbyPlayers.isEmpty()) {
    // There are players nearby!
}

---

### 7. `Placeholders.md`
*For PlaceholderAPI support.*

```markdown
# 📝 Placeholders

If you use **PlaceholderAPI**, you can use these variables in any plugin (Tab, Scoreboard, Chat).

| Placeholder | Output | Description |
| :--- | :--- | :--- |
| `%proxcord_status%` | `Linked` / `Not Linked` | Shows if the player has a linked Discord account. (Configurable in messages.yml) |
| `%proxcord_id%` | `123456...` / `None` | Displays the player's Discord User ID. |

> [!TIP]
> Use `%proxcord_status%` on your scoreboard to encourage players to link their accounts!