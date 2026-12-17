# Skill Trees

Each `SkillTree` represents a separate progression system. Its level, XP, point balances and purchased skills are independent from other trees.

Register a tree using `SkillRegistry.registerTree(SkillTree.builder(id).build())`.

```java
public static final SkillTree COMBAT = SkillRegistry.registerTree(
        SkillTree.builder(id("combat"))
                .icon(Items.IRON_SWORD)
                .background(ResourceLocation.withDefaultNamespace(
                        "textures/block/iron_block.png"
                ))
                .headerBackground(ResourceLocation.withDefaultNamespace(
                        "textures/block/dark_oak_planks.png"
                ))
                .leveling(LevelingProvider.linear(100, 50))
                .maxLevel(50)
                .pointsPerLevel(1, 2)
                .experienceBarColor(0xE56B58)
                .experienceBarBackgroundColor(0x9E5145)
                .allowDowngrade(true)
                .refundPoints(true)
                .build()
);
```

`id(String)` is a helper returning a namespaced `ResourceLocation` (see [Getting Started](Getting-Started)).

## Builder properties

| Method | Description | Default |
| --- | --- | --- |
| `icon(ItemLike)` / `icon(ResourceLocation)` | Tab icon | Book |
| `background(ResourceLocation)` | Scrolling canvas texture | Stone |
| `headerBackground(ResourceLocation)` | Tab strip texture | Deepslate tiles |
| `leveling(LevelingProvider)` | Required XP curve | Linear (100, 50) |
| `maxLevel(int)` | Maximum tree level, at least 1 | 100 |
| `pointsPerLevel(int, int)` | Constant skill and perk grants | 1 each |
| `skillPointsPerLevel(int / PointProvider)` | Skill point grant | 1 |
| `perkPointsPerLevel(int / PointProvider)` | Perk point grant | 1 |
| `available(Predicate<LivingEntity>)` | Tree accessibility | Always true |
| `allowDowngrade(boolean / Predicate<LivingEntity>)` | Whether downgrading is allowed | False |
| `refundPoints(boolean)` | Full or no refunds | True |
| `refundProvider(RefundProvider)` | Custom refund calculation | Full |
| `experienceBarColor(int)` | XP fill tint (RGB) | `0x80FF20` |
| `experienceBarBackgroundColor(int)` | XP background tint (RGB) | `0xFFFFFF` |
| `connectionTexture(ResourceLocation)` | Default connection texture | Skillworks connection |
| `connectionWidth(int)` | Connection thickness, 1–32 | 3 |

Tree availability is evaluated on the server. An unavailable tree cannot receive ordinary API XP grants or skill upgrades. It does not automatically erase stored progression or previously purchased effects. Use explicit progression operations if you need to revoke them.

## Names and translations

Tree names use `id.toLanguageKey("skilltree")`. For `examplemod:combat`, put the following in `assets/examplemod/lang/en_us.json`:

```json
{
    "skilltree.examplemod.combat": "Combat"
}
```

## Registry lookup

```java
SkillTree tree = SkillRegistry.tree(id("combat"));
List<SkillTree> trees = SkillRegistry.trees();
List<Skill> skills = SkillRegistry.skills(id("combat"));
```

Unknown tree IDs return `null` from `tree()`. Registry lists are snapshots. Register all definitions before the registry freezes.