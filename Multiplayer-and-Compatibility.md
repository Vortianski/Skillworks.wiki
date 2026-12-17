# Multiplayer and Compatibility

Skillworks uses the same Java definitions on the client and server. Register trees and skills during common initialization, not dynamically after a world opens. Clients and servers must have compatible Skillworks versions and skill-providing addons.

## Registry validation

The registry freezes before compatibility verification. It validates tree ownership and connection targets. Duplicate IDs and late registration are rejected.

The registry fingerprint compares structural information such as tree and skill IDs, ownership, maximum skill rank, point type, connections and explicit compatibility revisions. It does not compare arbitrary Java callback behavior or visual assets.

If you make an incompatible change to a custom provider or reward, register an explicit compatibility version on both sides during initialization:

```java
SkillRegistry.registerCompatibilityVersion(
        ResourceLocation.fromNamespaceAndPath("examplemod", "skills"),
        "1"
);
```

Increment this version when the change requires matching addon behavior. Register each owner once. The handshake is a compatibility check, not an anti-cheat mechanism.

## Server authority

The server stores and modifies progression. It evaluates availability, requirements, required XP, costs and upgrade eligibility, and synchronizes the relevant values to the client. A client upgrade request is validated again on the server.

Callbacks for gameplay conditions should be deterministic, inexpensive and free of side effects. Tooltip callbacks are client-side and should use their synchronized context rather than server-only state.

## Saved data and updates

Progression is stored through VortyLib data attachments. Keep IDs stable across releases. Removing a definition does not necessarily remove its saved rank, and reusing an old ID can restore previously saved progression. Test migrations when changing a skill's maximum rank, reward definitions or cost schedule. The framework cannot automatically migrate arbitrary custom reward state.

A tree may be excluded from registration with `SkillRegistry.disableTree(id)` before freeze, on both sides. This is not a runtime toggle and does not erase existing saved data.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No trees appear | Install an addon that registers them; check tree availability and common initialization. |
| Registry mismatch | Match client/server versions, IDs, connection definitions and compatibility revisions. |
| Registry is frozen | Move registration earlier; do not register from login events. |
| No XP from combat | Skillworks does not award action XP itself; call the API from your addon. |
| No tooltip | Add a `.tooltip(...)` provider. |
| Missing texture | Use the correct namespace and full texture path; ensure the resource is in the packaged JAR. |
| Incorrect reward after reload | Verify custom rewards are idempotent and clear effects at rank 0. |

Test both loaders in singleplayer and on dedicated servers before releasing your addon.