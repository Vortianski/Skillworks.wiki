# Progression API

`xox.labvorty.skillworks.api.SkillworksAPI` is the primary integration point for other mods. Do not manipulate attachments directly.

Skillworks stores progression per living entity and per tree. The API accepts `LivingEntity`, so it can also be used with NPCs. Perform gameplay queries and all mutations on the logical server, on the server thread.

## Granting experience and points

```java
SkillworksAPI.addExperience(player, ExampleSkills.COMBAT, 100);
SkillworksAPI.addPoints(player, ExampleSkills.COMBAT, PointType.SKILL, 2);
SkillworksAPI.addPoints(player, ExampleSkills.COMBAT, PointType.PERK, 5);
```

The first call calculates level-ups and point grants using the tree's providers. Experience grants are ignored if the tree is unavailable, unregistered or already at its level cap, or if the amount is not positive. Point grants modify the specified balance directly; negative amounts reduce it, clamped to zero.

Skillworks does not detect kills, mining, crafting or quest completion. Register gameplay events in your own mod and call the API when appropriate. For example, in a server-side quest completion handler:

```java
public static void onQuestCompleted(LivingEntity entity) {
    if (entity.level().isClientSide) {
        return;
    }

    SkillworksAPI.addExperience(entity, ExampleSkills.COMBAT, 250);
}
```

This is your addon's method, not an event supplied by Skillworks. You are responsible for calling it once per valid completion.

## Reading progression

```java
int strength = SkillworksAPI.getSkillLevel(player, ExampleSkills.STRENGTH.id());
int level = SkillworksAPI.getTreeLevel(player, ExampleSkills.COMBAT);
long xp = SkillworksAPI.getExperience(player, ExampleSkills.COMBAT);
long required = SkillworksAPI.getRequiredExperience(player, ExampleSkills.COMBAT);
int points = SkillworksAPI.getPoints(player, ExampleSkills.COMBAT, PointType.SKILL);
```

If you only know a skill ID:

```java
int strength = SkillworksAPI.getSkillLevel(
        player,
        ResourceLocation.fromNamespaceAndPath("examplemod", "strength")
);
```

An unknown or unlearned skill returns 0. Required XP returns 0 at the level cap. On the client, the required XP accessor uses synchronized state and may return 0 before it is available.

## API reference

All methods are static. In this table, `entity` is a `LivingEntity`, `tree` is a registered `SkillTree`, `skill` is a registered `Skill`, and IDs are `ResourceLocation` values.

| Method | Return | Purpose |
| --- | --- | --- |
| `getTreeData(entity, treeId)` | `TreeData` | Read immutable tree progression |
| `getSkillLevel(entity, skillId)` | `int` | Read individual skill rank |
| `getTreeLevel(entity, tree)` | `int` | Read tree level |
| `getExperience(entity, tree)` | `long` | Read current XP |
| `getRequiredExperience(entity, tree)` | `long` | Read next-level requirement |
| `getPoints(entity, tree, type)` | `int` | Read currency balance |
| `addExperience(entity, tree, long)` | `void` | Award XP and normal level-up points |
| `removeExperience(entity, tree, long)` | `void` | Remove current unspent XP, without losing levels |
| `addPoints(entity, tree, type, int)` | `void` | Modify available points |
| `setLevel(entity, tree, int)` | `void` | Administrative level override, without awarding points |
| `canUpgrade(entity, skill)` | `boolean` | Validate a purchase on the server |
| `canDowngrade(entity, skill)` | `boolean` | Validate a downgrade on the server |
| `upgrade(entity, skill)` | `boolean` | Attempt to purchase one rank |
| `downgrade(entity, skill)` | `boolean` | Attempt to remove one rank |
| `resetSkills(entity, tree)` | `void` | Respec registered nodes using refund policy |
| `reset(entity, tree)` | `void` | Reset the tree to initial progression |

The mutation methods are trusted developer APIs, not permissions for ordinary players. Validate your own network messages and event conditions before invoking them. `canUpgrade` and `canDowngrade` should be called server-side; client tooltips should use their synchronized context equivalents.

## Reading TreeData

```java
TreeData data = SkillworksAPI.getTreeData(player, ExampleSkills.COMBAT.id());
int rank = data.skillLevel(ExampleSkills.STRENGTH.id());
```

`TreeData` exposes `level()`, `experience()`, `skillPoints()`, `perkPoints()`, `skills()`, `skillLevel(id)` and `points(type)`. It is an immutable snapshot. Its `with...` methods create new values rather than changing the stored progression. Use the public API for updates.

## Optional integrations

For optional Skillworks support, isolate Skillworks imports inside a compatibility class and invoke it only after your loader confirms the mod is installed. For a required dependency, ordinary API calls are sufficient.