### The SoftBan command
**Description**: The `softban` command is used to quickly kick + delete messages from users directly from chat.

**Usage**: `!sban <user|@users>`

**Aliases**: None<br>
**Subcommands**: None (only params)

**Limitations**:<br>
User will not be soft banned if:
- They are the guild owner
- They have the `KICK_MEMBERS` permission
- They have the `MOD_KICK` LewdBot permission
- They are LewdBot

### Examples:

**1 - Softbanning a user by name**<br>
```java
@LewdBot sban Fabricio20#5913
```
This would ban + unban + delete messages from Fabricio20 (pls don't).