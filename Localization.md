---

### 4. `Localization.md`
*Explains how to translate messages.*

```markdown
# 💬 Localization

Proxcord supports **MiniMessage** (modern gradients) and legacy colors (`&a`). You can translate every message in `messages.yml`.

## 🎨 Color Formats
* **Legacy:** `&a` (Green), `&c` (Red)
* **Hex:** `&#FF0000` (Red)
* **Gradients:** `<gradient:blue:aqua>Hello World</gradient>`

## 📂 Default Messages

```yaml
prefix: "<gradient:blue:aqua>[Proxcord] </gradient>"
no-permission: "&cYou don't have permission!"
only-players: "&cOnly players can use this command."
reload-success: "&aConfiguration and language files reloaded!"
status-linked: "&aLinked"
status-unlinked: "&cNot Linked"

---

### 5. `Permissions.md`
*Lists commands and permissions.*

```markdown
# 🔒 Permissions & Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/voice` | `proxcord.voice` | Opens the Voice Settings GUI for players. |
| `/voice reload` | `proxcord.admin` | Reloads config and language files. |

> [!NOTE]
> Operators (`/op`) have all permissions by default.
```
<br>

<div align="center">

[**⬅️ ⚙️ Configuration**](Configuration) &nbsp; | &nbsp; [**Next: 🔒 Permissions ➡️**](Permissions)

</div>