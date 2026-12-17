# Connections and Requirements

Connections link two nodes within the same tree. They can provide a visual line and an upgrade prerequisite at the same time.

```java
.connection(SkillConnection.requiredLevel(STRENGTH.id(), 3))
```

Add this to the dependent skill's builder, not the prerequisite's builder.

## Connection types

| Factory | Behavior |
| --- | --- |
| `SkillConnection.visual(id)` | Draws a line without restricting purchases |
| `SkillConnection.unlocked(id)` | Requires the target to have at least one rank |
| `SkillConnection.requiredLevel(id, level)` | Requires the target to reach the given rank |
| `SkillConnection.notLeveled(id)` | Requires the target to have zero ranks |

Multiple connections must all pass. Requirements are directional even though a line is rendered only once per pair. For mutually exclusive skills, use `notLeveled` on both definitions (you can reference an ID directly to avoid static initialization cycles).

Connections cannot target themselves, missing skills or skills from another tree. Required levels above the target's maximum are rejected at registry validation. Avoid circular prerequisites that make a tree impossible to start; not all logical cycles can be detected automatically.

## Custom connection textures

```java
.connection(
        SkillConnection.requiredLevel(STRENGTH.id(), 3)
                .texture(id("textures/gui/connections/golden.png"))
)
```

Use a 16 × 3 texture. If no individual texture is specified, the owning tree's connection texture is used. See [Visual Customization](Visual-Customization).

## Custom requirements

A `SkillRequirement` combines a description component with a server-evaluated predicate:

```java
.requirement(new SkillRequirement(
        Component.literal("Requires Combat level 10"),
        (entity, data) -> data.level() >= 10
))
```

The predicate receives the living entity and the tree's current or proposed `TreeData`. Use the supplied data for same-tree rank checks so downgrade validation can evaluate a proposed change correctly.

```java
SkillRequirement healthy = new SkillRequirement(
        Component.literal("Requires at least 10 health"),
        (entity, data) -> entity.getHealth() >= 10
);

SkillRequirement experienced = new SkillRequirement(
        Component.literal("Requires level 5"),
        (entity, data) -> data.level() >= 5
);
```

Combine conditions:

```java
.requirement(SkillRequirement.all(
        Component.literal("Both conditions required"),
        healthy,
        experienced
))
```

Use `SkillRequirement.any(description, ...)` for OR logic. Separate top-level requirements are combined with AND.

## Visibility

Hide a node until a condition is met:

```java
.visible((entity, data) -> data.skillLevel(STRENGTH.id()) >= 2)
```

Hide or disable an entire tree using its `.available(entity -> ...)` builder method.

These conditions are evaluated server-side and synchronized for the GUI. Requirements should be side-effect-free. They do not automatically revoke purchased effects when an external condition changes. Skillworks rejects ordinary rank changes that would invalidate previously fulfilled dependent requirements.

Requirements are not automatically printed in tooltips. Use the synchronized `context.requirements()` values in a custom [tooltip](Tooltips).