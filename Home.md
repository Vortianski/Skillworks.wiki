# Skillworks

Skillworks is a Java-driven skill tree and progression library for Minecraft 1.21.1 on Fabric and NeoForge. It provides the infrastructure for custom skill trees without introducing its own gameplay progression.

Skillworks requires VortyLib. Installing Skillworks alone does not add playable skill trees. Another mod must register trees and skills, and decide how players or other living entities earn experience and points.

## Features

- Independent skill trees with separate levels, experience, skill points and perk points.
- Custom leveling curves, point distribution, upgrade costs and refund policies.
- Connected skills, custom requirements and visibility conditions.
- Scaling attribute rewards and rank-specific rewards.
- Custom reward implementations and tooltips.
- Customizable icons, backgrounds, connection textures and experience bar colors.
- Persistent progression and server-authoritative synchronization.
- Public API and administration commands.

## Documentation

| Page | Description |
| --- | --- |
| [Getting Started](Getting-Started) | Dependencies, setup and your first tree. |
| [Skill Trees](Skill-Trees) | Tree settings and registration. |
| [Skills](Skills) | Node definitions and customization. |
| [Leveling and Points](Leveling-and-Points) | Experience curves, currencies, costs and refunds. |
| [Connections and Requirements](Connections-and-Requirements) | Prerequisites, visibility and custom conditions. |
| [Rewards](Rewards) | Attributes, rank-specific effects and custom rewards. |
| [Tooltips](Tooltips) | Fully custom, rank-dependent tooltips. |
| [Visual Customization](Visual-Customization) | Textures, headers, icons and colors. |
| [Progression API](Progression-API) | Granting XP and reading or modifying progression. |
| [Commands](Commands) | Administration and testing. |
| [Multiplayer and Compatibility](Multiplayer-and-Compatibility) | Registry validation and server-side behavior. |
| [Complete Example](Complete-Example) | A sample addon with three connected skills. |

## Controls

Open the skill tree screen using the configurable keybind (K by default). Left-click a skill to upgrade it, or right-click to downgrade it when permitted. Drag empty canvas space to move around the tree, scroll to zoom, and use tabs to switch between trees.