# Building Rules with Java

The preferred Java authoring path is `DamageNexusRules` and `DamageRuleBuilder`.

## Identifier helper

```java
private static final String MOD_ID = "examplemod";

private static Identifier id(String path) {
    return Identifier.fromNamespaceAndPath(MOD_ID, path);
}
```

Always use namespaced identifiers owned by your mod.

## Basic rule

This rule adds four points of fire damage when the target is burning:

```java
public static final DamageRuleDefinition BURNING_STRIKE =
        DamageNexusRules.offensive(id("burning_strike"))
                .baseModification()
                .targetOnFire()
                .addBaseDamage(
                        DamageChannel.FIRE_ID,
                        4.0F
                )
                .trace("Burning Strike")
                .build();
```

Register it during `DamageNexusRegisterEvent`:

```java
event.registerGlobalRule(BURNING_STRIKE);
```

## Critical conditional multiplier

```java
public static final DamageRuleDefinition CRITICAL_MOMENTUM =
        DamageNexusRules.offensive(id("critical_momentum"))
                .conditionalMultiplier()
                .critical()
                .addGlobalPostMultiplier(0.25F)
                .trace("Critical Momentum")
                .build();
```

`0.25F` means `+25%`.

## Defensive mitigation

```java
public static final DamageRuleDefinition FIRE_GUARD =
        DamageNexusRules.defensive(id("fire_guard"))
                .mitigationSetup()
                .damageChannelIs(DamageChannel.FIRE_ID)
                .addChannelMitigation(
                        DamageChannel.FIRE_ID,
                        0.20F
                )
                .trace("Fire Guard")
                .build();
```

This is a defensive rule because it is intended to come from the victim side.

## Damage conversion

```java
public static final DamageRuleDefinition COLD_CONVERSION =
        DamageNexusRules.offensive(id("cold_conversion"))
                .typeScaling()
                .convertDamage(
                        DamageChannel.PHYSICAL_ID,
                        DamageChannel.COLD_ID,
                        0.30F
                )
                .trace("Cold Conversion")
                .build();
```

This converts 30% of eligible physical damage into cold damage.

## Gain extra damage

Conversion moves part of one channel into another. Gain-extra retains the original amount and creates an additional amount based on it.

```java
public static final DamageRuleDefinition GAIN_FIRE =
        DamageNexusRules.offensive(id("gain_fire"))
                .typeScaling()
                .gainExtraDamage(
                        DamageChannel.PHYSICAL_ID,
                        DamageChannel.FIRE_ID,
                        0.15F
                )
                .trace("Gain Fire Damage")
                .build();
```

## True damage

```java
public static final DamageRuleDefinition VOID_TOUCH =
        DamageNexusRules.offensive(id("void_touch"))
                .baseModification()
                .addTrueDamage(
                        DamageChannel.MAGIC_ID,
                        2.0F
                )
                .trace("Void Touch")
                .build();
```

True damage bypasses ordinary generic channel/global multipliers, post-multipliers, armor, and resistance. Use it sparingly.

## Final cancellation

```java
public static final DamageRuleDefinition EMERGENCY_BARRIER =
        DamageNexusRules.defensive(id("emergency_barrier"))
                .finalOverride()
                .targetHealthBelow(0.10F)
                .cancelDamage("examplemod:emergency_barrier")
                .replace()
                .stackingGroup(id("emergency_barrier"))
                .trace("Emergency Barrier")
                .build();
```

Final cancellation belongs in `FINAL_OVERRIDE`.

The condition is evaluated against the transaction context. This example does not implement cooldowns or consumption; those concerns require an appropriate provider, condition, attachment, or external state system.

## Composed conditions

```java
DamageRuleDefinition rule =
        DamageNexusRules.offensive(id("boss_finisher"))
                .conditionalMultiplier()
                .whenAllOf(
                        DamageNexusConditions.targetIsBoss(),
                        DamageNexusConditions.targetHealthBelow(0.25F),
                        DamageNexusConditions.not(
                                DamageNexusConditions.targetOnFire()
                        )
                )
                .addGlobalPostMultiplier(0.35F)
                .build();
```

Multiple `.when(...)` calls are also combined as required top-level conditions.

## Priorities

```java
DamageNexusRules.offensive(id("ordered_rule"))
        .typeScaling()
        .priority(650)
        .addChannelPreMultiplier(
                DamageChannel.COLD_ID,
                0.20F
        )
        .build();
```

Higher priority runs earlier within the same phase.

## Stacking policies

```java
.stack()
.uniqueSource()
.highestValue()
.lowestValue()
.replace()
```

Optionally share a stacking key:

```java
.stackingGroup(id("elemental_weapon_bonus"))
```

Use a group when several differently named rules should compete with or replace one another.

## Generic condition and operation methods

The builder shortcuts are convenience methods. Any registered condition or operation can be attached directly:

```java
DamageNexusRules.any(id("custom_rule"))
        .phase(DamagePhase.GLOBAL_ADJUSTMENT)
        .when(customCondition)
        .operation(customOperation)
        .build();
```

## Validation

`build()` validates at least the following:

- non-null ID, role, phase, and stacking policy;
- at least one operation;
- no null condition or operation;
- every operation supports the selected phase;
- the resulting definition satisfies `DamageRuleValidator`.

Treat a validation failure as a rule-definition bug rather than catching it and continuing.
