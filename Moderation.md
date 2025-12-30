# 👮 Moderation

Enforcer provides powerful moderation tools to help staff manage server rules effectively and fairly.

All moderation commands use the default prefix:

---

## 🔨 Available Moderation Commands

| Command | Description |
|-------|------------|
| `>kick @user [reason]` | Kick a member from the server |
| `>ban @user [reason]` | Ban a member from the server |
| `>mute @user <time> [reason]` | Timeout a member |
| `>unmute @user` | Remove timeout |
| `>warn @user <reason>` | Warn a member |
| `>clear <amount>` | Delete messages |

---

## 🧾 Reasons & Logging

- All moderation actions support optional reasons  
- Actions are logged in the configured log channel  
- Moderator name and time are recorded  

---

## 🔐 Permissions

Moderation commands require:
- Appropriate Discord permissions  
- Moderator role (if configured)  

Users without permissions cannot run these commands.

---

## ⚠ Notes

- Enforcer cannot moderate users with higher roles  
- Bot role must be above the target user