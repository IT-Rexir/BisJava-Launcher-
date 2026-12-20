# BisJava — Development Plan

**Project identity:** BISJAVA — AETHER FORGE × NEON CORE  
**Tagline:** Built Beyond Vanilla  
**Status:** Initial fork identity and Android package namespace only. Not a release.

## 1. What this first setup changes

- Android application ID: `io.github.itrexir.bisjava`.
- Android launcher label: `BisJava`.
- Repository front page and development documentation now identify the independent BisJava project.
- Existing Starling/Horizon source, build machinery, and upstream license/third-party notices are retained.

This does **not** yet replace the in-game/launcher UI, alter the native game engine, add a multi-version runtime, or implement Java mod loaders.

## 2. Architecture tracks

### Track A — Preserve the native engine
- Keep the Rust/Vulkan engine and existing Android lifecycle, storage, touch input, diagnostics, and native mod APIs intact.
- Establish repeatable ARM64 debug builds before changing gameplay-facing code.
- Compare performance and startup behavior against the unmodified upstream baseline.

### Track B — BisJava interface
- Audit the existing launcher screens and navigation before replacing components.
- Apply the AETHER FORGE × NEON CORE design system consistently: obsidian base, emerald/aurora green, electric cyan, holographic white, restrained circuit motion.
- Add reduced-motion and low-effects modes.
- Avoid continuous high-cost blur, particle, or glow rendering during gameplay.

### Track C — Version compatibility
- The inherited source documents a Minecraft Java 26.3 target. Do not assume it can launch every Minecraft version.
- Build a compatibility matrix from source-supported versions and actual device tests.
- The desired 1.21+ catalogue must be gated by tested runtime support; unsupported entries remain unavailable.
- Do not bundle Mojang game assets. Require the user's own legitimate game files and Microsoft entitlement where applicable.

### Track D — Mod ecosystem
- Keep native `.hmod` support clearly labelled as the Starling/Horizon native mod system.
- Java `.jar` mods require a separate Java runtime and loader integration.
- Fabric, Forge, NeoForge, and Quilt are not considered supported until installation, launch, dependency resolution, and in-game tests pass for each supported game version.
- Modrinth and CurseForge integration must respect their APIs, licensing, attribution, and download policies.

### Track E — Android delivery
- Build ARM64 first; add other ABIs only when tested.
- Use GitHub Actions for reproducible builds.
- Publish the complete corresponding source for every distributed build as required by the inherited license.
- Use BisJava-specific signing keys; never reuse upstream Starling release credentials.

## 3. Initial acceptance gates

1. The fork builds from a clean checkout.
2. The installed package is `io.github.itrexir.bisjava` and displays `BisJava`.
3. Existing worlds and user data are not overwritten by migration or branding changes.
4. Startup, touch controls, storage access, diagnostics, and offline behavior are regression-tested.
5. Version and mod support claims match tested compatibility, not planned features.

## 4. Upstream and licensing

This project is based on Starling/Horizon. Preserve `LICENSE`, `LICENSES/`, `THIRD_PARTY_NOTICES.md`, and all required notices. Review the complete Starling Additional Terms and PolyForm Shield terms before distributing builds. In particular, the fork's source availability, free distribution, independent identity, and no-monetization requirements must be met.
