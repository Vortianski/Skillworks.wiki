# Rewards

Rewards describe what a purchased skill does. Skillworks provides attribute rewards by default and supports custom implementations through `SkillReward`.

## Scaling attribute rewards

```java
.maxLevel(5)
.reward(AttributeReward.addValue(Attributes.ATTACK_DAMAGE, 0.5))
```

The amount is multiplied by the current skill rank. At rank 3, this grants +1.5 attack damage. Several rewards can be attached to a skill.

For other attribute modifier operations, use the record constructor:

```java
.reward(new AttributeReward(
        Attributes.MOVEMENT_SPEED,
        0.05,
        AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL
))
```

This applies the specified vanilla modifier operation with the amount multiplied by the rank. The attribute must exist on the entity for the reward to apply.

## Rank-specific rewards

Use `.reward(rank, reward)` to define an effect for an exact rank:

```java
.maxLevel(3)
.reward(1, AttributeReward.addValue(Attributes.MAX_HEALTH, 2))
.reward(2, AttributeReward.addValue(Attributes.MAX_HEALTH, 5))
.reward(3, AttributeReward.addValue(Attributes.MAX_HEALTH, 10))
.reward(3, AttributeReward.addValue(Attributes.ARMOR, 2))
```

| Rank | Health bonus | Armor bonus |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | +2 | 0 |
| 2 | +5 | 0 |
| 3 | +10 | +2 |

Rank-specific rewards replace the previous rank's specific rewards. They do not accumulate. A rank without an explicit reward has no rank-specific effect. Ordinary scaling rewards can coexist with rank-specific rewards and remain active.

A rank-specific reward receives level 1 when active and level 0 when inactive. The amount is not multiplied by the actual skill rank.

## Custom rewards

Implement `SkillReward` to integrate with another system:

```java
package com.example.examplemod.skill;

import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.entity.LivingEntity;
import xox.labvorty.skillworks.reward.SkillReward;

public final class AbilityReward implements SkillReward {
    @Override
    public void apply(LivingEntity entity, ResourceLocation modifierId, int level) {
        // Update your ability system using modifierId as the source key.
        // A level of 0 must remove this source's effect.
        // Reapplying the same level must not duplicate the effect.
    }

    @Override
    public Component description(int level) {
        return Component.literal("Unlocks an ability");
    }
}
```

Register with `.reward(new AbilityReward())`. The example is an integration skeleton; implement the actual ability logic in your addon.

`apply()` must be idempotent. It can run when progression changes or an entity loads, so do not simply give items or increment permanent counters every time. Use the supplied modifier ID as a stable source key, replace previous effects, and clean up on level 0. Custom rewards should not manipulate unrelated modifiers.

`description()` is optional and is not automatically rendered. Developers can include descriptions in their [tooltips](Tooltips).

Test rewards after upgrading, downgrading, respec, death, relogging and server restart. If you remove a reward or rename a skill in a released addon, provide any cleanup or migration necessary for your own persistent effects.