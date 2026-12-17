# Skills

A skill is an upgradeable node inside a skill tree. All nodes use the same `Skill` definition, whether they cost skill points or perk points. The currency does not change how connections, requirements or rewards work.

```java
public static final Skill STRENGTH = SkillRegistry.register(
        Skill.builder(id("strength"), COMBAT)
                .position(0, 0)
                .icon(Items.IRON_SWORD)
                .completedIcon(Items.DIAMOND_SWORD)
                .pointType(PointType.SKILL)
                .maxLevel(10)
                .cost(rank -> rank + 1)
                .reward(AttributeReward.addValue(Attributes.ATTACK_DAMAGE, 0.5))
                .tooltip(context -> List.of(
                        context.skill().name(),
                        Component.literal("Attack damage: +" + context.rank() * 0.5)
                ))
                .build()
);
```

## Builder properties

| Method | Description | Default |
| --- | --- | --- |
| `position(int, int)` | Canvas-relative X and Y coordinates | 0, 0 |
| `icon(ItemLike / ResourceLocation)` | Normal icon | Paper |
| `completedIcon(ItemLike / ResourceLocation)` | Icon at maximum rank | Normal icon |
| `background(ResourceLocation)` | Optional node frame | None |
| `maxLevelBackground(ResourceLocation)` | Frame at maximum rank | Normal frame |
| `size(int)` | Node size, 16–128 | 26 |
| `pointType(PointType)` | Upgrade currency | `PERK` |
| `maxLevel(int)` | Maximum rank, at least 1 | 1 |
| `cost(int / CostProvider)` | Upgrade price | 1 |
| `connection(SkillConnection)` | Directed prerequisite / visual edge | None |
| `requirement(SkillRequirement)` | Additional condition | None |
| `visible(BiPredicate<LivingEntity, TreeData>)` | Node visibility | Always true |
| `reward(SkillReward)` | Scaling or custom reward | None |
| `reward(int, SkillReward)` | Reward for an exact rank | None |
| `tooltip(SkillTooltip)` | Custom tooltip lines | Empty |
| `tooltipColor(int)` | Fallback title color | White |

All skill IDs must be unique across the registry, not merely within one tree. Use a distinct namespace for your mod. Positions are relative to the canvas center, with positive X to the right and positive Y downward.

## Translation keys

```json
{
    "skill.examplemod.strength": "Strength",
    "skill.examplemod.strength.description": "Increases melee damage."
}
```

`skill.name()` and `skill.description()` produce translatable components. They are not automatically inserted into a tooltip; add them explicitly if desired.

See [Connections and Requirements](Connections-and-Requirements), [Rewards](Rewards), [Tooltips](Tooltips) and [Visual Customization](Visual-Customization) for details.