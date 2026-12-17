# Tooltips

Skillworks does not automatically generate node tooltips. Each skill can supply its own list of Minecraft text components through the `SkillTooltip` interface. Without a provider, the node has no tooltip.

Tab name tooltips and rank labels under nodes are separate from the custom skill tooltip.

## Basic tooltip

```java
.tooltip(context -> List.of(
        context.skill().name(),
        context.skill().description()
))
```

The snippet uses `java.util.List` and the skill's translation keys. For custom text, use `Component.literal()` or `Component.translatable()`.

## Dynamic tooltip

```java
.tooltip(context -> {
    List<Component> lines = new ArrayList<>();

    lines.add(context.skill().name());
    lines.add(context.skill().description().copy().withStyle(ChatFormatting.GRAY));
    lines.add(Component.empty());
    lines.add(Component.literal("Level: " + context.rank()
            + " / " + context.skill().maxLevel()));

    if (!context.maxed()) {
        lines.add(Component.literal("Cost: " + context.upgradeCost()));
    } else {
        lines.add(Component.literal("Maximum level").withStyle(ChatFormatting.GOLD));
    }

    return lines;
})
```

Imports: `net.minecraft.ChatFormatting`, `net.minecraft.network.chat.Component`, `java.util.List`, `java.util.ArrayList`.

## Rank-specific tooltip

```java
.tooltip(context -> switch (context.rank()) {
    case 0 -> List.of(context.skill().name(), Component.literal("Not unlocked"));
    case 1 -> List.of(context.skill().name(), Component.literal("+2 Maximum Health"));
    case 2 -> List.of(context.skill().name(), Component.literal("+5 Maximum Health"));
    default -> List.of(context.skill().name(), Component.literal("+10 Maximum Health"),
            Component.literal("+2 Armor"));
})
```

This example assumes a three-rank skill with the rewards shown on the [Rewards](Rewards) page.

## Tooltip context

| Accessor | Description |
| --- | --- |
| `skill()` | Current skill definition |
| `data()` | Current tree progression |
| `rank()` | Current skill rank |
| `nextRank()` | Next rank, capped at maximum |
| `maxed()` | Whether the skill has reached its maximum rank |
| `upgradeCost()` | Server-evaluated upgrade price |
| `canUpgrade()` | Server-evaluated upgrade eligibility |
| `canDowngrade()` | Server-evaluated downgrade eligibility |
| `requirements()` | List of booleans for top-level custom requirements, in declaration order |

Use `context.data().skillLevel(otherSkill.id())` for same-tree connection checks. For a custom requirement, you can color its description according to its synchronized state:

```java
for (int i = 0; i < context.requirements().size(); i++) {
    boolean met = context.requirements().get(i);
    lines.add(context.skill().requirements().get(i).description().copy()
            .withStyle(met ? ChatFormatting.GREEN : ChatFormatting.RED));
}
```

Here `lines` is your mutable list inside the tooltip callback.

## Colors

```java
.tooltipColor(0xE5B86A)
```

This is the fallback color for the first tooltip line. An explicit color on that line takes priority. Other lines use the component styles you supply. The tooltip background and border are not changed by this setting.

Tooltip callbacks run on the client and may be evaluated repeatedly while hovering. Keep them lightweight, return a non-null list and use synchronized context values instead of invoking server-only conditions. Avoid client-only class references in common registration code.