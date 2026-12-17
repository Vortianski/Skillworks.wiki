# Leveling and Points

All progression rules are defined in Java. Each tree starts at level 1 with zero XP and zero points. Skill ranks start at 0. XP is measured toward the next tree level, not as a lifetime total.

## Leveling providers

`LevelingProvider` is a functional interface whose `requiredExperience(int level)` method returns the XP needed to advance from the current level.

```java
.leveling(LevelingProvider.linear(100, 50))
.leveling(LevelingProvider.polynomial(100, 50, 2))
.leveling(LevelingProvider.exponential(100, 1.15))
```

Choose one provider per tree. If `n = level - 1`, the formulas are:

| Provider | Required XP |
| --- | --- |
| Linear | `base + growth * n` |
| Polynomial | `base + growth * n^power` |
| Exponential | `base * multiplier^n` |

Built-in formulas round upward. Base XP must be positive, additive growth nonnegative, polynomial power positive and exponential multiplier at least 1. Custom results below 1 are clamped to 1.

A custom provider is equally valid:

```java
.leveling(level -> 100L + 50L * (level - 1))
```

Keep providers deterministic and cheap to evaluate. Very large grants with custom curves may be processed over multiple server ticks. At maximum level, no further XP is required.

## Point distribution

Each tree has two independent currencies: `PointType.SKILL` and `PointType.PERK`.

```java
.pointsPerLevel(1, 2)
```

Or use separate dynamic providers:

```java
.skillPointsPerLevel(level -> level % 5 == 0 ? 1 : 0)
.perkPointsPerLevel(level -> level % 10 == 0 ? 3 : 1)
```

A `PointProvider` receives the newly reached level, not the previous one. Intermediate level grants are included when several levels are gained. Negative grants are treated as zero.

## Upgrade costs

On a skill:

```java
.cost(2)
```

Or use `CostProvider`:

```java
.cost(rank -> rank + 1)
```

The input is the rank before purchasing an upgrade. This schedule charges 1 point for rank 1, 2 for rank 2, and so on. The effective cost is at least 1; free purchases are not supported by this implementation.

## Downgrading and refunds

On a tree:

```java
.allowDowngrade(true)
.refundPoints(true)
```

Or define a condition and custom refund:

```java
.allowDowngrade(entity -> entity.isCrouching())
.refundProvider((purchasedFromRank, upgradeCost) -> upgradeCost / 2)
```

`refundPoints(false)` disables refunds. Refunds use the current price schedule, not historical purchase prices. Respec also uses the refund provider. Keep costs stable between releases or explicitly migrate balances; a changed schedule could over-refund existing purchases. Custom refund amounts should not exceed the intended purchase price.

The admin `setLevel` API sets the level without awarding points or changing purchased skills. Use `addExperience` for normal progression.