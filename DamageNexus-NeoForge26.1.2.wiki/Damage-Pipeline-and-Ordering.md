# Damage Pipeline and Ordering

DamageNexus uses an ordered phase pipeline. The objective is to make combat calculations deterministic and to prevent unrelated integrations from mutating one shared number at arbitrary times.

## Phase order

### 1. `BASE_MODIFICATION`

Creates or adds base damage components.

Typical operations:

- `addBaseDamage`
- `addTrueDamage`

Use this phase when introducing an amount of damage, not when scaling an amount that already exists.

### 2. `TYPE_SCALING`

Applies channel-aware scaling and conversion.

Typical operations:

- channel pre-multipliers;
- global pre-multipliers;
- damage conversion;
- gaining extra damage based on another channel.

This is the appropriate stage for effects such as “20% of physical damage becomes fire damage” or “gain 15% of physical damage as cold.”

### 3. `CRITICAL_HIT`

Processes critical-hit behavior and critical-specific rule contributions.

DamageNexus also contains vanilla critical bridge processors so vanilla critical behavior participates in the structured pipeline.

### 4. `CONDITIONAL_MULTI`

Applies multipliers that depend on combat conditions.

Examples:

- increased damage against burning targets;
- increased damage below a health threshold;
- conditional post-multipliers.

### 5. `GLOBAL_ADJUSTMENT`

Applies broad late offensive adjustments after type-specific work.

Global post-multipliers can run here. Use this phase when a modifier should affect the combined eligible packet rather than one channel or one base source.

### 6. `MITIGATION_SETUP`

Collects and adjusts defensive state before final mitigation is resolved.

Typical operations:

- temporary channel resistance;
- channel mitigation;
- global mitigation;
- armor-effectiveness changes.

Vanilla armor, protection enchantments, resistance effects, and DamageNexus mitigation processors are integrated into this stage.

### 7. `FINAL_OVERRIDE`

Performs explicit final intervention.

Typical operations:

- override final damage;
- cancel damage.

This is deliberately late and restrictive. Earlier phases should express ordinary modifications through their own operations instead of replacing the final result.

## Processor ordering within a phase

Every `DamagePhaseProcessor` has a priority:

```java
default int getPriority() {
    return PRIORITY_MOD_STANDARD;
}
```

Higher values run earlier.

The public priority constants are:

```java
DamagePhaseProcessor.PRIORITY_VANILLA      // 0
DamagePhaseProcessor.PRIORITY_MOD_STANDARD // 100
DamagePhaseProcessor.PRIORITY_OVERRIDE     // 1000
```

DamageNexus also has a detailed internal priority table for its vanilla bridges and built-in processors.

## Rule ordering within a phase

Runtime rules are collected from providers, resolved according to stacking policy, and then ordered by descending rule priority.

```java
DamageNexusRules.offensive(id("example"))
        .baseModification()
        .priority(600)
        .addBaseDamage(DamageChannel.FIRE_ID, 3.0F)
        .build();
```

A rule with priority `600` executes before a rule with priority `500` in the same phase.

## Pre-multipliers and post-multipliers

Pre- and post-multipliers are separate operations because they occupy different points in the calculation.

A pre-multiplier affects eligible damage before later adjustments and mitigation. A post-multiplier is a later scaling layer and is controlled by the application bucket's `affectedByPostMultiplier` flag.

DamageNexus represents additive multiplier contributions as decimal values:

```java
0.20F   // +20%
-0.15F  // -15%
```

Do not pass `20.0F` to mean 20%.

## Pre-multiplier buckets

Pre-multiplier buckets allow independent families of modifiers to be accumulated and identified.

DamageNexus registers built-in buckets for:

- critical damage;
- each built-in channel;
- generic damage;
- vanilla difficulty;
- vanilla special attacks;
- vanilla spear attacks;
- vanilla player attack scaling;
- vanilla projectile scaling.

External integrations may register an additional bucket during `DamageNexusRegisterEvent`:

```java
private static int MY_BUCKET_ID;

private static void onDamageNexusRegister(DamageNexusRegisterEvent event) {
    MY_BUCKET_ID = event.registerPreMultiplierBucket(
            Identifier.fromNamespaceAndPath("examplemod", "my_multiplier")
    );
}
```

The numeric ID is assigned during registration. Store it only after the event callback runs.

## Application bucket behavior

The following summary describes the principal intent of each bucket.

| Bucket | Cooldown | Melee crit | Projectile crit | Generic multipliers | Mitigation |
|---|---:|---:|---:|---:|---:|
| `VANILLA_MELEE_BASE` | Yes | Yes | No | Yes | Yes |
| `VANILLA_MELEE_ENCHANTMENT` | Yes | Yes | No | Yes | Yes |
| `VANILLA_WEAPON_SPECIAL` | Yes | Yes | No | Yes | Yes |
| `VANILLA_PROJECTILE_BASE` | No | No | No | Yes | Yes |
| `VANILLA_PROJECTILE_ENCHANTMENT` | No | No | No | Yes | Yes |
| `VANILLA_PROJECTILE_CRIT_BONUS` | No | No | No | Post/global only as configured | Yes |
| `VANILLA_OTHER_BASE` | No | No | No | Yes | Yes |
| `DN_RULE_BASE` | No | No | No | Yes | Yes |
| `DN_TRUE_DAMAGE` | No | No | No | No ordinary channel/global multipliers | No |

`DN_TRUE_DAMAGE` still accepts an explicit application-scoped pre-multiplier because that relationship is deliberately specified by the caller.

## Phase validation

`DamageRuleBuilder.build()` validates that each operation supports the selected phase. A mismatched rule fails during construction instead of silently doing the wrong work at runtime.

For example, this is invalid because base damage belongs to `BASE_MODIFICATION`:

```java
DamageNexusRules.offensive(id("invalid"))
        .finalOverride()
        .addBaseDamage(DamageChannel.FIRE_ID, 3.0F)
        .build();
```

Use phase-specific builder methods and treat validation failures as design errors.
