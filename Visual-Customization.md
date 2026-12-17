# Visual Customization

Skillworks uses vanilla-friendly assets by default, while allowing every tree and skill to specify its own textures. Resource packs may replace these assets and translations normally, but cannot register gameplay definitions.

## Texture paths

Texture arguments are full resource locations, including `textures/` and `.png`.

```java
ResourceLocation.withDefaultNamespace("textures/block/iron_block.png")
ResourceLocation.fromNamespaceAndPath("examplemod", "textures/gui/skills/strength.png")
```

The second texture belongs at `common/src/main/resources/assets/examplemod/textures/gui/skills/strength.png`.

Use 16 × 16 images for icons, node backgrounds and tiled backgrounds, and 16 × 3 images for connection textures. The current renderer assumes those source dimensions; larger images should be resized to fit before use.

## Tree appearance

```java
.icon(Items.IRON_SWORD)
.background(ResourceLocation.withDefaultNamespace("textures/block/iron_block.png"))
.headerBackground(ResourceLocation.withDefaultNamespace("textures/block/dark_oak_planks.png"))
.experienceBarColor(0xE56B58)
.experienceBarBackgroundColor(0x9E5145)
.connectionTexture(id("textures/gui/connections/default.png"))
.connectionWidth(3)
```

The header changes with the selected tree. Without a custom header, deepslate tiles are used. XP foreground and background colors are independent RGB tints applied to neutral textures.

## Skill appearance

```java
.icon(Items.IRON_SWORD)
.completedIcon(Items.DIAMOND_SWORD)
.size(32)
```

You can use a texture instead of an item for either icon. A completed icon is only displayed at maximum rank. Without an explicit background, only the icon is drawn.

For vanilla-style frames:

```java
.background(ResourceLocation.withDefaultNamespace(
        "textures/gui/sprites/advancements/challenge_frame_unobtained.png"
))
.maxLevelBackground(ResourceLocation.withDefaultNamespace(
        "textures/gui/sprites/advancements/challenge_frame_obtained.png"
))
```

Use `task_frame_unobtained.png` and `task_frame_obtained.png` for ordinary perk nodes if desired. Skillworks does not assign frames based on the currency automatically.

Rank labels scale with canvas zoom. They are normally white with a shadow, briefly green after an upgrade, and golden at maximum rank.

## Connections

Individual connections can override their tree's connection texture:

```java
.connection(SkillConnection.unlocked(STRENGTH.id())
        .texture(id("textures/gui/connections/golden.png")))
```

Connections are drawn as straight textured lines, with width controlled by the tree. They do not change color according to rank or unlock state. If both endpoints declare the same edge, it is drawn once, preferring a custom texture over the tree default. Avoid conflicting explicit textures for the same pair.

## Asset organization

```text
assets/examplemod/
├── lang/en_us.json
└── textures/gui/
    ├── skills/
    │   ├── strength.png
    │   └── strength_completed.png
    └── connections/
        └── golden.png
```

Only include custom assets you actually reference. Vanilla item icons and textures do not need to be copied into your mod.