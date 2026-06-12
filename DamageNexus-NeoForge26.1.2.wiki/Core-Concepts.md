# Core Concepts

This page defines the terms used throughout the DamageNexus API.

## Damage transaction

A damage transaction is one managed instance of damage moving through the DamageNexus pipeline.

Rules and processors receive a `DamageRuleContext`. It combines two interfaces:

- `DamageContextView` for inspecting stable transaction state;
- `DamageMutationContext` for requesting controlled mutations.

Important view methods include:

```java
boolean isManaged();
LivingEntity attacker();
LivingEntity victim();
DamageSource source();
long damageId();
DamageChannel getInitialChannel();
boolean hasActiveDamageInChannel(DamageChannel channel);
DamagePhase currentPhase();
boolean isCritical();
boolean isDamageCancelled();
```

Mutations are requested through `try...` methods rather than by editing internal state directly. Each request returns a `DamageMutationResult`, allowing integrations to distinguish an applied mutation, a harmless no-op, and a rejected mutation.

## Damage channels

A damage channel identifies the semantic type of part of a damage packet.

Built-in channel identifiers include:

| Channel | Identifier constant |
|---|---|
| Untyped | `DamageChannel.UNTYPED_ID` |
| Physical | `DamageChannel.PHYSICAL_ID` |
| Fire | `DamageChannel.FIRE_ID` |
| Cold | `DamageChannel.COLD_ID` |
| Lightning | `DamageChannel.LIGHTNING_ID` |
| Magic | `DamageChannel.MAGIC_ID` |
| Wither | `DamageChannel.WITHER_ID` |
| Kinetic | `DamageChannel.KINETIC_ID` |
| Poison | `DamageChannel.POISON_ID` |

Rules generally reference channels by `Identifier`. Runtime contexts use resolved `DamageChannel` values.

A packet may contain several channels at once. For example, an attack may retain physical damage while gaining additional fire damage.

## Application buckets

A `DamageApplicationBucket` records where a damage amount came from and which later systems are allowed to affect it.

The built-in buckets are:

| Bucket | Intended source |
|---|---|
| `VANILLA_MELEE_BASE` | Vanilla attack damage and offensive effects |
| `VANILLA_MELEE_ENCHANTMENT` | Sharpness, Smite, Bane, and similar deltas |
| `VANILLA_WEAPON_SPECIAL` | Weapon-specific bonuses such as mace or spear bonuses |
| `VANILLA_PROJECTILE_BASE` | Base projectile damage |
| `VANILLA_PROJECTILE_ENCHANTMENT` | Projectile enchantment damage |
| `VANILLA_PROJECTILE_CRIT_BONUS` | Vanilla projectile critical bonus |
| `VANILLA_OTHER_BASE` | Fall, fire, explosion, environmental, magic, and other vanilla damage |
| `DN_RULE_BASE` | Normal flat damage added by DamageNexus rules |
| `DN_TRUE_DAMAGE` | Damage that bypasses ordinary generic scaling and mitigation |

Buckets are not merely labels. Each bucket declares whether it is affected by melee cooldown, melee criticals, projectile criticals, application pre-multipliers, channel/global pre-multipliers, post-multipliers, and mitigation.

Use `DN_RULE_BASE` for ordinary modded flat damage. Use true damage only when bypass behavior is intentional.

## Damage phases

DamageNexus processes a transaction through these phases:

```java
BASE_MODIFICATION
TYPE_SCALING
CRITICAL_HIT
CONDITIONAL_MULTI
GLOBAL_ADJUSTMENT
MITIGATION_SETUP
FINAL_OVERRIDE
```

A rule belongs to exactly one phase. Its operations must support that phase.

Phase selection is part of the meaning of a rule. Adding flat damage, converting damage, configuring mitigation, and overriding final damage are not interchangeable actions and should occur at their designated points.

See [[Damage Pipeline and Ordering]].

## Rule roles

A `DamageRuleRole` describes how a rule participates in the transaction:

- offensive;
- defensive;
- any/role-neutral.

Use an offensive rule for attacker-originated bonuses. Use a defensive rule for victim-originated protection. Use `ANY` only where the rule genuinely does not depend on which side supplied it.

Role is separate from source location. A rule can come from an item, projectile, entity, datapack, vanilla bridge, or Java provider.

## Conditions and operations

A rule has:

- zero or more conditions;
- one or more operations.

All top-level conditions must pass for the rule to execute. Logical condition factories allow nested `allOf`, `anyOf`, and `not` expressions.

Operations perform mutations such as:

- adding base or true damage;
- adding pre- or post-multipliers;
- converting damage;
- gaining extra damage from another channel;
- adding resistance or mitigation;
- changing armor effectiveness;
- overriding or cancelling final damage.

## Priority

Rules in the same phase are ordered by descending priority. Higher values execute first.

The default builder priority is `500`.

Processors also have priorities. Higher-priority processors execute earlier within their phase.

Priority should express a real ordering requirement. Do not assign extreme values merely to force an integration ahead of everything else.

## Stacking

Rule stacking determines what happens when several runtime rules share a stacking key.

Available policies are:

| Policy | Behavior |
|---|---|
| `STACK` | Keep every rule |
| `UNIQUE_SOURCE` | Keep one rule per group, phase, role, and concrete runtime source |
| `HIGHEST_VALUE` | Keep the rule with the highest operation stacking value |
| `LOWEST_VALUE` | Keep the rule with the lowest operation stacking value |
| `REPLACE` | Keep the selected replacement for the stacking key |

The stacking key is `stackingGroup` when present; otherwise it is the rule ID.

`UNIQUE_SOURCE` includes details such as provider type, source location, source item, equipment slot, owner entity, and source entity. Two different armor slots therefore remain distinct sources.

## Entries and affixes

A **damage entry** is a named, displayable bundle of one or more rules.

An **affix** is a named, rarity-bearing bundle of one or more entries.

The hierarchy is:

```text
ItemStack
└── DamageNexusItemEntries
    ├── direct DamageEntryDefinition values
    └── DamageAffixDefinition values
        └── DamageEntryDefinition values
            └── DamageRuleDefinition values
```

Entries and affixes are stored as synchronized item data components. See [[Item Entries and Affixes]].

## Contributions and traces

DamageNexus records contributions with source, operation, phase, channel, bucket, value, status, and optional display metadata.

Mutation results and trace labels are useful for determining:

- which source added a value;
- why a mutation was rejected;
- which stacking rule won;
- whether an operation ran in the wrong phase;
- how vanilla and modded contributions interacted.
