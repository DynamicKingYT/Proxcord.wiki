# ❓ FAQ & Troubleshooting

### Q: Players aren't getting moved!
1.  **Check Linking:** Ensure they have linked their account using `/discord link` (DiscordSRV).
2.  **Check IDs:** Ensure the `guild-id` and `near-channel-id` are correct in `config.yml`.
3.  **Check Permissions:** Make sure the **Discord Bot Role** has the `Move Members` permission in that voice channel.

### Q: I see "DiscordSRV is missing" in the console.
You must install **DiscordSRV** for Proxcord to function. It handles the account linking security.

### Q: Does this support BungeeCord/Velocity?
Currently, this is a **Spigot/Paper** plugin only. It runs on the backend server.

### Q: Can I change the messages?
Yes! Edit `plugins/Proxcord/messages.yml`. You can use Hex colors and gradients.