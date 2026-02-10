# 🎙️ Proxcord: Enterprise Proximity Voice

> **TIP:** New to Proxcord? Start with the [Configuration Guide](Configuration) to get set up in under 5 minutes.

**Proxcord** is an advanced bridge between **Minecraft** and **Discord**. It automatically detects when players are near each other in‑game and moves them into a dedicated voice channel on Discord. The plugin focuses on **performance**, **security**, and **ease of use**.

---  

## 🧠 How It Works (Logic Flow)

```mermaid
graph TD
    A["Player Joins"] --> B{"Is Account Linked?"}
    B -- No --> C["❌ Send 'Link Account' Message"]
    B -- Yes --> D{"Is in Discord Voice?"}
    D -- No --> E["💤 Do Nothing (Wait)"]
    D -- Yes --> F{"Is Near Another Player?"}
    F -- Yes --> G["🔥 MOVE to Proximity Channel"]
    F -- No --> H["🏠 RETURN to Lobby Channel"]

🚀 Features & Installation Quick‑Start