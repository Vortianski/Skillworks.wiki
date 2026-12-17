# Commands

The `/skillworks` root command requires permission level 2 or higher. These commands are intended for administrators and testing. They accept one living entity as the target, including players and supported NPCs.

| Command | Description |
| --- | --- |
| `/skillworks xp <target> <tree> <amount>` | Grant positive XP |
| `/skillworks remove_xp <target> <tree> <amount>` | Remove unspent XP |
| `/skillworks level <target> <tree> <level>` | Set tree level without awarding points |
| `/skillworks points <target> <tree> skill <amount>` | Modify skill points |
| `/skillworks points <target> <tree> perk <amount>` | Modify perk points |
| `/skillworks upgrade <target> <skill>` | Attempt a normal rank purchase |
| `/skillworks downgrade <target> <skill>` | Attempt a normal downgrade |
| `/skillworks inspect <target> [tree]` | Show readable progression information |
| `/skillworks respec <target> <tree>` | Reset purchased skills and apply refund policy |
| `/skillworks reset <target> <tree>` | Reset all progression for a tree |

Upgrade and downgrade still enforce requirements and available points. Normal command output uses the default text color; errors use red. Inspect displays levels, XP, balances and purchased ranks rather than dumping NBT.

## Example

With the tree from [Complete Example](Complete-Example) installed:

```mcfunction
/skillworks xp @s examplemod:combat 1000
/skillworks points @s examplemod:combat skill 10
/skillworks points @s examplemod:combat perk 10
/skillworks upgrade @s examplemod:strength
/skillworks inspect @s examplemod:combat
```

Use `@s` when executing as a player. From the server console, use the player's name or a selector resolving to a single living entity. IDs must match registered definitions. Ordinary players do not need operator permissions to purchase skills through the GUI.