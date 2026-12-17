# Getting Started

Skillworks is a library, not a standalone RPG progression mod. This guide is intended for developers using Java, Minecraft 1.21.1 and either Fabric or NeoForge. Examples use Mojang mappings and Java 21.

## Adding the dependency

Install Skillworks and VortyLib in your development environment and declare them as dependencies. For a local development build, publish Skillworks to Maven Local from its own project if Maven publishing is configured:

```powershell
.\gradlew publishToMavenLocal
```

In your addon project's Gradle repository configuration:

```groovy
repositories {
    mavenLocal()
}
```

Use the actual group, artifact IDs and version published by your Skillworks build. For an Architectury project, compile the common module against the common artifact and include the corresponding loader artifact in each platform module. For example, if your published coordinates follow the pattern below:

```groovy
// common/build.gradle
dependencies {
    modImplementation "${skillworks_group}:${skillworks_common_artifact}:${skillworks_version}"
}

// fabric/build.gradle
dependencies {
    modImplementation "${skillworks_group}:${skillworks_fabric_artifact}:${skillworks_version}"
}

// neoforge/build.gradle
dependencies {
    modImplementation "${skillworks_group}:${skillworks_neoforge_artifact}:${skillworks_version}"
}
```

These property names are illustrative; define them in your project using the published coordinates. Do not bundle a second copy of Skillworks into your addon. Keep VortyLib available as well.

In Fabric's `fabric.mod.json`, add to the existing `depends` object:

```json
"skillworks": "*"
```

In NeoForge's `neoforge.mods.toml` (replace `examplemod` with your own mod ID):

```toml
[[dependencies.examplemod]]
modId = "skillworks"
type = "required"
versionRange = "[1.0.0,)"
ordering = "AFTER"
side = "BOTH"
```

Use a version range matching the release you actually support.

## Registration

Register definitions from common initialization on both physical sides, before the registry freezes. Use your own mod namespace for every ID. Do not register skills only in a client entrypoint or when a player joins.

```java
package com.example.examplemod.init;

import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.item.Items;
import xox.labvorty.skillworks.skill.Skill;
import xox.labvorty.skillworks.skill.SkillRegistry;
import xox.labvorty.skillworks.skill.SkillTree;

public final class ExampleSkills {
    public static final SkillTree COMBAT = SkillRegistry.registerTree(
            SkillTree.builder(id("combat"))
                    .icon(Items.IRON_SWORD)
                    .build()
    );

    public static final Skill STRENGTH = SkillRegistry.register(
            Skill.builder(id("strength"), COMBAT)
                    .position(0, 0)
                    .icon(Items.IRON_AXE)
                    .build()
    );

    private ExampleSkills() {
    }

    public static void register() {
    }

    private static ResourceLocation id(String path) {
        return ResourceLocation.fromNamespaceAndPath("examplemod", path);
    }
}
```

Call `ExampleSkills.register()` from your common initializer. Calling the empty method initializes the static fields once. See [Complete Example](Complete-Example) for a playable demonstration.

## Test your registration

Launch the game with both mods, enter a world and press K. Grant experience with `/skillworks xp @s examplemod:combat 100` as an operator. Skillworks will not grant experience automatically; your addon is responsible for doing so through the [Progression API](Progression-API).