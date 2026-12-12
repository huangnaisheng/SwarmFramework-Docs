# Swarm Framework — Official Documentation

**Fab Store Page:** [Multiplayer Swarm & Pooling Framework on Fab](https://www.fab.com/listings/327d5a91-de94-46eb-a888-dda0ba3fb598)  
**Publisher:** [EthanForge](https://www.fab.com/sellers/EthanForge) | **Support:** [2980994852@qq.com](mailto:2980994852@qq.com)  
**Engine Compatibility:** Unreal Engine 5.8 (officially pre-built on Fab; C++ source compatible with UE 5.4+)  
**Network Support:** Dedicated Server, Listen Server, and Standalone (100% Replicated)  
**Module Type:** Runtime C++ Plugin (`SwarmFramework`)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Installation](#2-installation)
3. [Quick Start (Under 3 Minutes)](#3-quick-start-under-3-minutes)
4. [Core Architecture](#4-core-architecture)
5. [Wave Spawner Setup (Inline & DataTable)](#5-wave-spawner-setup-inline--datatable)
6. [Spatial Hash Query API (Auto-Aim & AOE)](#6-spatial-hash-query-api-auto-aim--aoe)
7. [Combat Integration (GAS & Standard UE Damage)](#7-combat-integration-gas--standard-ue-damage)
8. [Magnetized Pickups](#8-magnetized-pickups)
9. [Project Settings & Debug Visualization](#9-project-settings--debug-visualization)
10. [Multiplayer Architecture Notes](#10-multiplayer-architecture-notes)
11. [FAQ & Troubleshooting](#11-faq--troubleshooting)

---

## 1. Overview

**Swarm Framework** is a lightweight, zero-intrusion C++ gameplay plugin designed for horde-survival, bullet-heaven ("Survivors"-like), action-RPG, and tower-defense games in Unreal Engine.

Unlike monolithic templates that force you to reparent your `GameMode`, `GameState`, `PlayerState`, or `Character`, Swarm Framework operates entirely through a **World Subsystem** (`USwarmSubsystem`) and modular **Actor Components** (`USwarmWaveSpawnerComponent`, `USwarmTargetComponent`), allowing you to drop high-performance multiplayer swarm mechanics into any existing project in minutes.

### Key Features
- **Dynamic 2D Spatial Hash Grid:** Replaces expensive `O(N^2)` physics overlaps with `O(1)` bucket lookups for swarm separation steering, auto-aim nearest-target searches, radial AOE queries, and directional cone cleaves.
- **Anti-Tearing Networked Object Pool:** Recycles enemies and pickups across Server and Clients without runtime `SpawnActor`/`Destroy` garbage-collection spikes or client movement interpolation tearing.
- **Plug-and-Play Wave Spawner Component:** Author waves via `UDataTable` or inline arrays with multi-batch concurrency, automatic pool prewarming, ground-projected ring placement, active enemy caps, and infinite **Endless Mode** scaling.
- **Dual Damage & Reward Pipeline:** Works out-of-the-box with **Gameplay Ability System (GAS)** (`GameplayEffect` + `SetByCaller` tags) AND automatically falls back to Unreal's native `UGameplayStatics::ApplyDamage` / Blueprint events for non-GAS projects.

---

## 2. Installation

1. Install the plugin from **Fab / Epic Games Launcher** to your engine version, or copy the `SwarmFramework` folder into your project's `Plugins/` directory:
   ```text
   <YourProject>/Plugins/SwarmFramework/SwarmFramework.uplugin
   ```
2. Launch your project in Unreal Editor.
3. Go to **Edit -> Plugins**, search for **Swarm Framework**, ensure it is **Enabled**, and restart the Editor if prompted.

*(For C++ users)* Add `"SwarmFramework"` to `PublicDependencyModuleNames` inside your module's `.Build.cs` file:
```csharp
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "SwarmFramework" });
```

---

## 3. Quick Start (Under 3 Minutes)

You can get a networked swarm spawning and chasing players in **3 simple steps** without modifying your existing `Character` or `GameMode`:

### Step 1: Create an Enemy Blueprint
1. In the Content Browser, right-click -> **Blueprint Class** -> select **`SwarmEnemyBase`** as the parent class (e.g., `BP_SwarmZombie`).
2. Open `BP_SwarmZombie`, assign your `SkeletalMesh` (or attach a `StaticMesh`), and tweak default properties under the **Swarm** category (`BaseMaxHealth`, `BaseMovementSpeed`, `BaseCollisionDamage`, `SeparationRadius`).

### Step 2: (Optional) Create a Pickup Blueprint
1. Create a Blueprint subclass of **`SwarmPickupBase`** (e.g., `BP_ExpGem`).
2. Add a visual mesh/particle component and set `PickupValue` (e.g., `50.0`).
3. Assign `BP_ExpGem` to **`Drop Pickup Class`** inside `BP_SwarmZombie`.

### Step 3: Add the Wave Spawner Component
1. Open your **`GameState` Blueprint** (or drop an empty Actor with `Replicates = true` into your level).
2. Click **+ Add** and attach **`Swarm Wave Spawner Component`**.
3. In the Details panel under **Swarm | Waves -> Inline Waves**, click `+` to add a wave, add a batch to **Batches**, and select `BP_SwarmZombie` as the `EnemyClass`.
4. Press **Play**! Pools will automatically prewarm and enemies will spawn in a ring around your players.

> **Tip:** By default, `bFallbackToPlayerControllers` is enabled in Project Settings, so enemies immediately track all active player Pawns. For finer control (such as decoys, defense objectives, or disabling aggro when a player dies/cloaks), attach **`Swarm Target Component`** to your player Character or target Actor.

---

## 4. Core Architecture

| Class / Interface | Base Class | Responsibility |
| --- | --- | --- |
| `USwarmSubsystem` | `UTickableWorldSubsystem` | World-scoped spatial hash grid, class-bucketed Enemy/Pickup object pools, spatial queries, and target registry. Zero tick cost when debug drawing is off. |
| `USwarmWaveSpawnerComponent` | `UActorComponent` | Server-authoritative wave progression, pool prewarming, ground-snapped ring spawning, endless scaling, and replicated wave UI state. |
| `USwarmTargetComponent` | `UActorComponent` | Zero-intrusion component that registers/unregisters its owning Actor as a valid chase & magnet target. |
| `ASwarmEnemyBase` | `ACharacter` | Pooled, replicated swarm enemy featuring staggered navigation timers, separation steering, wave stat scaling, and GAS/native damage support. |
| `ASwarmPickupBase` | `AActor` | Pooled, replicated magnetized pickup with throttled target scanning and GAS/Blueprint reward delivery. |
| `USwarmDeveloperSettings` | `UDeveloperSettings` | Project Settings panel (`Project Settings -> Plugins -> Swarm Framework`). |
| `ISwarmPoolableInterface` | `UInterface` | Blueprint/C++ lifecycle hooks (`OnPoolAcquired` / `OnPoolReleased`). |

---

## 5. Wave Spawner Setup (Inline & DataTable)

`USwarmWaveSpawnerComponent` supports two authoring workflows:

### Option A: DataTable Workflow (Recommended for Production)
1. In the Content Browser, click **Miscellaneous -> Data Table** and choose **`SwarmWaveDefinition`** as the Row Structure.
2. Add rows for each wave:
   - **WaveDisplayName:** Localized UI title (replicated to clients).
   - **WaveDuration:** Time in seconds before automatically advancing to the next wave.
   - **bAdvanceEarlyWhenCleared:** Advances immediately once all batches finish spawning and `ActiveEnemyCount == 0`.
   - **Batches:** Add multiple `FSwarmSpawnBatch` entries per wave (e.g., Batch 0 spawns 100 minions every `0.8s`; Batch 1 has `StartDelay = 15.0s` to spawn 2 elite bosses mid-wave).
3. Assign the Data Table to **`Wave Data Table`** on `USwarmWaveSpawnerComponent`.

### Option B: Endless Mode
Enable **`bEndlessMode`** on `USwarmWaveSpawnerComponent` to loop waves indefinitely after the last authored wave completes. Each full cycle automatically compounds:
- `EndlessHealthScalePerCycle` (default `+30%` HP per loop)
- `EndlessDamageScalePerCycle` (default `+15%` damage per loop)
- `EndlessCountScalePerCycle` (default `+20%` spawn count per loop)

### Blueprint Controls & UI Binding
- **Controls (Server):** `StartWaves()`, `StopWaves()`, `StartNextWave()`, `JumpToWave(WaveNumber)`.
- **HUD Queries (Client & Server):** `GetCurrentWaveNumber()`, `GetCurrentWaveDisplayName()`, `GetRemainingWaveTime()`, `IsWaveActive()`.
- **Events:** Bind your UMG HUD directly to `OnWaveStarted` (fires on both Server and Clients via RepNotify) and `OnAllWavesFinished`.

---

## 6. Spatial Hash Query API (Auto-Aim & AOE)

Your player weapons and abilities can query the exact same spatial hash grid used by the swarm—eliminating costly physics sphere/cone overlaps against hundreds of capsules!

In Blueprints, call **Get World Subsystem (`SwarmSubsystem`)** and use:

- **`Find Closest Enemy (Center, MaxRadius, IgnoreActor)`**  
  Returns the single nearest active `ASwarmEnemyBase` within `MaxRadius`. Ideal for auto-firing survivor projectiles, chain lightning, and turrets.
- **`Query Enemies In Radius (Center, Radius, IgnoreActor)`**  
  Returns all active enemies inside `Radius` (dynamically scales cell search bounds for any radius). Ideal for explosions, shockwaves, and aura damage.
- **`Query Enemies In Cone (Origin, ForwardDir, Radius, HalfAngleDegrees, IgnoreActor)`**  
  Returns all active enemies within a 2D horizontal cone. Ideal for melee sword cleaves, shotgun blasts, and flamethrowers.

*(C++ Optimization)* C++ callers can invoke `Swarm->QueryNeighbors(Center, Radius, ReusableArray, IgnoreActor)` with a member `TArray<ASwarmEnemyBase*>` to perform zero-allocation queries every frame.

---

## 7. Combat Integration (GAS & Standard UE Damage)

### Damaging Swarm Enemies (Player -> Enemy)
Both workflows are supported simultaneously out-of-the-box:
1. **Direct API:** Call `Enemy->ApplySwarmDamage(DamageAmount, DamageCauser)` in Blueprint or C++.
2. **Standard Unreal Damage:** Call `UGameplayStatics::ApplyDamage(Enemy, ...)`—`ASwarmEnemyBase` overrides `AActor::TakeDamage` and routes it automatically into `ApplySwarmDamage`.

To add hit-flash materials, floating damage numbers, or death VFX, implement **`Event On Health Updated`** / **`Event On Enemy Death`** in your Enemy Blueprint, or bind to the `OnEnemyDamaged` / `OnEnemyDied` delegates.

### Dealing Damage to Players (Enemy -> Player)
When an enemy reaches `AttackRange` of its target:
- **GAS Mode:** If `DamageEffectClass` (`UGameplayEffect`) is assigned on the enemy AND the target implements `IAbilitySystemInterface` / owns a `UAbilitySystemComponent`, the enemy applies a `GameplayEffectSpec` to the target. If `DamageSetByCallerTag` is also set, `-ScaledCollisionDamage` is automatically injected via `SetSetByCallerMagnitude`.
- **Standard Fallback:** If `DamageEffectClass` is left empty (or the target has no ASC), the enemy automatically calls `UGameplayStatics::ApplyDamage` on the target.

---

## 8. Magnetized Pickups

`ASwarmPickupBase` throttles idle player scans (`TargetSearchInterval = 0.2s`) so hundreds of uncollected gems on the ground consume negligible CPU. Once a valid target enters `MagnetRange`, the pickup smoothly accelerates toward the target and triggers collection within `CollectRange`.

- **GAS Reward Delivery:** Assign `PickupEffectClass` and `ValueSetByCallerTag` (e.g., `SetByCaller.Exp`) to inject `PickupValue` directly into the collector's `AbilitySystemComponent`.
- **Blueprint / Non-GAS Delivery:** Implement **`Event On Picked Up (Collector, Value)`** in your pickup Blueprint or bind to `OnPickupCollected`.
- **Global Magnet Power-Up:** Iterate active pickups on the server and call `Pickup->ForceMagnetToActor(PlayerPawn)` to pull every orb across the map regardless of distance.

---

## 9. Project Settings & Debug Visualization

Navigate to **Edit -> Project Settings -> Plugins -> Swarm Framework** (`USwarmDeveloperSettings`):

| Setting | Default | Description |
| --- | --- | --- |
| `GridCellSize` | `100.0` | World size (cm) of each 2D spatial hash cell. Keep roughly >= average enemy `SeparationRadius`. |
| `PoolParkingOffset` | `(0, 0, -10000)` | Offset from `UWorld::OriginLocation` where pooled actors sleep while hidden. |
| `MaxPoolSizePerClass` | `0` (Unlimited) | Caps sleeping instances per subclass; excess actors are destroyed on release. |
| `bFallbackToPlayerControllers` | `true` | Automatically tracks active PlayerController Pawns when no `USwarmTargetComponent` is registered. |
| `bDrawDebugGrid` | `false` | Draws occupied spatial hash cells color-coded from Green (sparse) to Red (dense). |

### Console Command
During PIE or Standalone play, press `~` and enter:
```text
Swarm.DebugGrid 1
```
to toggle live world-space spatial hash cell heatmaps and per-cell occupancy counts (`Swarm.DebugGrid 0` to turn off).

---

## 10. Multiplayer Architecture Notes

- **Server Authority:** Spatial hashing, navigation timers, separation math, and object pool state transitions run **exclusively on the Server**. Client ticks are disabled (`SetActorTickEnabled(false)`) on both `ASwarmEnemyBase` and `ASwarmPickupBase`.
- **Zero Teleport Tearing:** `PendingSpawnLocation` is declared prior to `bPooled` in replication layout. When an enemy wakes from the pool, `OnRep_Pooled` snaps the client actor to `PendingSpawnLocation` and flags `CharacterMovement->bNetworkSmoothingComplete = true`, preventing client interpolation from streaking across the map from the underground parking spot.
- **Physics Sleep Safety:** Pooled enemies switch `CharacterMovement` to `MOVE_None` and disable collision before moving to the parking spot, eliminating floor-sweep and overlap storms among sleeping actors.

---

## 11. FAQ & Troubleshooting

- **Q: In PIE with 2+ players, why don't players see each other?**  
  Ensure your PIE **Net Mode** (under the three-dots menu next to Play) is set to **Play As Listen Server** or **Play As Client**, rather than *Play Standalone* (which launches isolated offline worlds).
- **Q: Enemies spawn slightly above or below sloped terrain.**  
  Ensure **`bProjectSpawnToGround`** is enabled on `USwarmWaveSpawnerComponent` and that your ground mesh blocks the `WorldStatic` collision channel.
- **Q: How do I stop enemies from chasing a dead or downed player in co-op?**  
  Attach `USwarmTargetComponent` to your player Character and call `SwarmTargetComp->SetTargetable(false)` upon death, then `SetTargetable(true)` upon respawn.
