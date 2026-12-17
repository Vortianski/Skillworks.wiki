# Complete Example

This example registers one Combat tree and three connected skills. It demonstrates scaling rewards, rank-specific rewards, a custom tooltip, an individual connection texture and dynamic costs. It is designed to be copied into an addon, not into Skillworks itself.

```java
package com.example.examplemod.init;

import net.minecraft.ChatFormatting;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.item.Items;
import xox.labvorty.skillworks.level.LevelingProvider;
import xox.labvorty.skillworks.reward.AttributeReward;
import xox.labvorty.skillworks.skill.PointType;
import xox.labvorty.skillworks.skill.Skill;
import xox.labvorty.skillworks.skill.SkillConnection;
import xox.labvorty.skillworks.skill.SkillRegistry;
import xox.labvorty.skillworks.skill.SkillTree;

import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public final class ExampleSkills {
    public static final SkillTree COMBAT = SkillRegistry.registerTree(
            SkillTree.builder(id("combat"))
                    .icon(Items.IRON_SWORD)
                    .background(ResourceLocation.withDefaultNamespace("textures/block/iron_block.png"))
                    .headerBackground(ResourceLocation.withDefaultNamespace("textures/block/dark_oak_planks.png"))
                    .leveling(LevelingProvider.linear(100, 50))
                    .maxLevel(50)
                    .pointsPerLevel(1, 2)
                    .experienceBarColor(0xE56B58)
                    .experienceBarBackgroundColor(0x9E5145)
                    .allowDowngrade(true)
                    .refundPoints(true)
                    .build()
    );

    public static final Skill STRENGTH = SkillRegistry.register(
            Skill.builder(id("strength"), COMBAT)
                    .position(0, 0)
                    .icon(Items.IRON_SWORD)
                    .completedIcon(Items.DIAMOND_SWORD)
                    .background(frame("challenge", false))
                    .maxLevelBackground(frame("challenge", true))
                    .size(32)
                    .pointType(PointType.SKILL)
                    .maxLevel(10)
                    .reward(AttributeReward.addValue(Attributes.ATTACK_DAMAGE, 0.5))
                    .tooltipColor(0xE56B58)
                    .tooltip(context -> {
                        List<Component> lines = new ArrayList<>();
                        lines.add(context.skill().name());
                        lines.add(context.skill().description().copy().withStyle(ChatFormatting.GRAY));
                        lines.add(Component.literal("Level: " + context.rank() + " / " + context.skill().maxLevel()));
                        lines.add(Component.literal("Attack damage: +" + context.rank() * 0.5));

                        if (!context.maxed()) {
                            lines.add(Component.literal("Cost: " + context.upgradeCost()));
                        }

                        return lines;
                    })
                    .build()
    );

    public static final Skill VITALITY = SkillRegistry.register(
            Skill.builder(id("vitality"), COMBAT)
                    .position(-65, -50)
                    .icon(Items.APPLE)
                    .completedIcon(Items.GOLDEN_APPLE)
                    .background(frame("task", false))
                    .maxLevelBackground(frame("task", true))
                    .pointType(PointType.PERK)
                    .maxLevel(3)
                    .connection(SkillConnection.requiredLevel(STRENGTH.id(), 2))
                    .reward(1, AttributeReward.addValue(Attributes.MAX_HEALTH, 2))
                    .reward(2, AttributeReward.addValue(Attributes.MAX_HEALTH, 5))
                    .reward(3, AttributeReward.addValue(Attributes.MAX_HEALTH, 10))
                    .reward(3, AttributeReward.addValue(Attributes.ARMOR, 2))
                    .tooltipColor(0x75C967)
                    .tooltip(context -> switch (context.rank()) {
                        case 0 -> List.of(context.skill().name(), Component.literal("Requires Strength II"));
                        case 1 -> List.of(context.skill().name(), Component.literal("+2 Maximum Health"));
                        case 2 -> List.of(context.skill().name(), Component.literal("+5 Maximum Health"));
                        default -> List.of(context.skill().name(), Component.literal("+10 Maximum Health"),
                                Component.literal("+2 Armor"));
                    })
                    .build()
    );

    public static final Skill PRECISION = SkillRegistry.register(
            Skill.builder(id("precision"), COMBAT)
                    .position(65, -50)
                    .icon(Items.BOW)
                    .completedIcon(Items.CROSSBOW)
                    .background(frame("task", false))
                    .maxLevelBackground(frame("task", true))
                    .pointType(PointType.PERK)
                    .maxLevel(5)
                    .connection(SkillConnection.requiredLevel(STRENGTH.id(), 3)
                            .texture(ResourceLocation.fromNamespaceAndPath(
                                    "skillworks", "textures/gui/skill_connection.png"
                            )))
                    .cost(rank -> rank + 1)
                    .reward(AttributeReward.addValue(Attributes.ATTACK_SPEED, 0.1))
                    .tooltipColor(0x70BFE8)
                    .tooltip(context -> List.of(
                            context.skill().name(),
                            Component.literal(String.format(Locale.ROOT, "Attack speed: +%.1f", context.rank() * 0.1)),
                            Component.literal(context.maxed() ? "Fully mastered" : "Cost: " + context.upgradeCost())
                    ))
                    .build()
    );

    public static void register() {
    }

    private static ResourceLocation id(String path) {
        return ResourceLocation.fromNamespaceAndPath("examplemod", path);
    }

    private static ResourceLocation frame(String type, boolean completed) {
        return ResourceLocation.withDefaultNamespace(
                "textures/gui/sprites/advancements/" + type + "_frame_"
                        + (completed ? "obtained" : "unobtained") + ".png"
        );
    }
}
```

Call `ExampleSkills.register()` during common initialization. The Precision connection explicitly uses the existing Skillworks texture so this example requires no new image asset. Replace it with your own texture to test a different appearance.

## Translations

Save in `assets/examplemod/lang/en_us.json`:

```json
{
    "skilltree.examplemod.combat": "Combat",
    "skill.examplemod.strength": "Strength",
    "skill.examplemod.strength.description": "Increases melee damage.",
    "skill.examplemod.vitality": "Vitality",
    "skill.examplemod.vitality.description": "Improves survivability.",
    "skill.examplemod.precision": "Precision",
    "skill.examplemod.precision.description": "Increases attack speed."
}
```

For a localized production addon, also move the hardcoded tooltip lines into translation keys.

## Testing

With a fresh player:

```mcfunction
/skillworks xp @s examplemod:combat 1000
/skillworks inspect @s examplemod:combat
```

Expected: tree level 6, current XP 0, required XP 350, 5 skill points and 10 perk points. Upgrade Strength twice to unlock Vitality and three times to unlock Precision. Vitality rank 3 grants +10 maximum health and +2 armor; downgrading to rank 2 removes the armor and leaves +5 health. Precision's five ranks cost 1, 2, 3, 4 and 5 perk points (15 in total).

Grant additional points if needed and test downgrades, respec, relogging and multiplayer. Use the public API to award experience from your own gameplay events.