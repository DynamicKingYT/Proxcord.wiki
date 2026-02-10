# 🎙️ Proxcord: Enterprise Proximity Voice

> [!TIP]
> **New to Proxcord?** Start with the [Configuration Guide](Configuration) to get set up in under 5 minutes.

**Proxcord** is an advanced bridge between **Minecraft** and **Discord**. It automatically detects when players are near each other in-game and moves them into a dedicated voice channel on Discord. It is designed for **performance**, **security**, and **ease of use**.

---

## 🧠 Logic Flow (How it Works)
This diagram explains the decision-making process Proxcord uses every tick.

```mermaid
graph TD
    A["Player Joins"] --> B{"Is Account Linked?"}
    B -- No --> C["❌ Send 'Link Account' Message"]
    B -- Yes --> D{"Is in Discord Voice?"}
    D -- No --> E["💤 Do Nothing (Wait)"]
    D -- Yes --> F{"Is Near Another Player?"}
    F -- Yes --> G["🔥 MOVE to Proximity Channel"]
    F -- No --> H["🏠 RETURN to Lobby Channel"]


Feature             | Description

⚡ Zero-Lag Scanner | Runs asynchronously to ensure your server TPS never drops, even with 100+ players.
🔒 Secure Linking   | Powered by DiscordSRV to ensure no one can spoof their identity.
🌍 Global Ready     | Full messages.yml support with Hex Colors (&#FF0000) and Gradients.
🔌 Developer API    | Fire custom events when players join voice or link accounts.


📥 Installation Quick-Start
Download Proxcord.jar and drop it into /plugins.

Ensure you have [DiscordSRV](https://www.google.com/search?q=https://spigotmc.org/resources/discordsrv.18494/&authuser=1) installed.

Restart the server.

Edit plugins/Proxcord/config.yml to set your Guild ID and Voice Channel ID.

Run /voice reload.

[!WARNING] Common Error: If the bot isn't moving players, make sure the Discord Bot Role has the Move Members permission in your Discord Server settings!