# Conditions and Operations

DamageNexus provides factory classes for built-in rule components:

```java
DamageNexusConditions
DamageNexusOperations
```

`DamageRuleBuilder` exposes shortcuts for most of these methods.

## Built-in conditions

### Logical composition

```java
DamageNexusConditions.always();
DamageNexusConditions.allOf(conditionA, conditionB);
DamageNexusConditions.anyOf(conditionA, conditionB);
DamageNexusConditions.not(condition);
```

### Combat state

```java
DamageNexusConditions.critical();
DamageNexusConditions.targetOnFire();
DamageNexusConditions.damageChannelIs(channelId);
```

### Health ratios

```java
DamageNexusConditions.attackerHealthBelow(0.50F);
DamageNexusConditions.attackerHealthAbove(0.50F);
DamageNexusConditions.targetHealthBelow(0.25F);
DamageNexusConditions.targetHealthAbove(0.75F);
```

Ratios use the range `0.0` to `1.0`.

### Mob effects

```java
DamageNexusConditions.attackerHasEffect(effectId);
DamageNexusConditions.targetHasEffect(effectId);
```

### Damage types

```java
DamageNexusConditions.damageTypeIs(damageTypeId);
DamageNexusConditions.damageTypeTag(damageTypeTag);
```

`damageSourceTag(...)` is a deprecated legacy alias. Prefer `damageTypeTag(...)`.

### Entity checks

```java
DamageNexusConditions.targetEntityTypeIs(entityTypeId);
DamageNexusConditions.targetEntityTypeTag(entityTypeTag);
DamageNexusConditions.targetMobCategoryIs(category);
DamageNexusConditions.targetIsBoss();

DamageNexusConditions.attackerEntityTypeIs(entityTypeId);
DamageNexusConditions.attackerEntityTypeTag(entityTypeTag);
DamageNexusConditions.attackerMobCategoryIs(category);
DamageNexusConditions.attackerIsBoss();
```

Boss checks use the DamageNexus boss entity-type tag.

## Built-in operations

### Add base damage

```java
DamageNexusOperations.addBaseDamage(
        DamageChannel.FIRE_ID,
        4.0F
);
```

The default application bucket is `DN_RULE_BASE`.

An explicit bucket may be supplied:

```java
DamageNexusOperations.addBaseDamage(
        DamageChannel.PHYSICAL_ID,
        DamageApplicationBucket.DN_RULE_BASE,
        3.0F
);
```

### Add true damage

```java
DamageNexusOperations.addTrueDamage(
        DamageChannel.MAGIC_ID,
        2.0F
);
```

### Channel pre-multiplier

```java
DamageNexusOperations.addChannelPreMultiplier(
        DamageChannel.COLD_ID,
        0.20F
);
```

An explicit pre-multiplier bucket may be supplied:

```java
DamageNexusOperations.addChannelPreMultiplier(
        DamageChannel.COLD_ID,
        id("frost_mastery"),
        0.20F
);
```

### Global pre-multiplier

```java
DamageNexusOperations.addGlobalPreMultiplier(0.10F);

DamageNexusOperations.addGlobalPreMultiplier(
        id("berserk"),
        0.10F
);
```

### Post-multipliers

```java
DamageNexusOperations.addChannelPostMultiplier(
        DamageChannel.FIRE_ID,
        0.15F
);

DamageNexusOperations.addGlobalPostMultiplier(0.15F);
```

### Conversion

```java
DamageNexusOperations.convertDamage(
        DamageChannel.PHYSICAL_ID,
        DamageChannel.FIRE_ID,
        0.30F
);
```

Conversion removes the converted portion from the source channel and moves it to the target channel.

### Gain extra damage

```java
DamageNexusOperations.gainExtraDamage(
        DamageChannel.PHYSICAL_ID,
        DamageChannel.LIGHTNING_ID,
        0.20F
);
```

Gain-extra preserves the original damage and adds a derived amount.

### Temporary resistance and mitigation

```java
DamageNexusOperations.addTemporaryResistance(
        DamageChannel.FIRE_ID,
        15.0F
);

DamageNexusOperations.addChannelMitigation(
        DamageChannel.FIRE_ID,
        0.20F
);

DamageNexusOperations.addGlobalMitigation(0.10F);
```

Resistance rating and direct mitigation percentage are different concepts. Use the one appropriate to your design.

### Armor effectiveness

```java
DamageNexusOperations.multiplyArmorEffectiveness(0.75F);
```

This changes how effective armor is for the current transaction. It does not directly multiply final damage.

### Final override and cancellation

```java
DamageNexusOperations.overrideFinalDamage(1.0F);
DamageNexusOperations.cancelDamage();
DamageNexusOperations.cancelDamage("examplemod:barrier");
```

These operations belong in `FINAL_OVERRIDE`.

## Decimal convention

Ratios and percentages use decimal values:

| Desired effect | Value |
|---|---:|
| +10% | `0.10F` |
| +25% | `0.25F` |
| -20% | `-0.20F` |
| 30% conversion | `0.30F` |

## Serialized type IDs

Built-in condition type IDs use the `damagenexus` namespace, including:

```text
damagenexus:always
damagenexus:all_of
damagenexus:any_of
damagenexus:not
damagenexus:is_critical
damagenexus:target_on_fire
damagenexus:damage_channel_is
damagenexus:damage_type_is
damagenexus:damage_type_tag
damagenexus:attacker_health_below
damagenexus:target_health_below
damagenexus:attacker_entity_type_is
damagenexus:target_entity_type_is
damagenexus:attacker_is_boss
damagenexus:target_is_boss
```

Built-in operation type IDs include:

```text
damagenexus:add_base_damage
damagenexus:add_true_damage
damagenexus:add_channel_pre_multiplier
damagenexus:add_channel_post_multiplier
damagenexus:add_global_pre_multiplier
damagenexus:add_global_post_multiplier
damagenexus:convert_damage
damagenexus:gain_extra_damage
damagenexus:add_temporary_resistance
damagenexus:add_channel_mitigation
damagenexus:add_global_mitigation
damagenexus:multiply_armor_effectiveness
damagenexus:override_final_damage
damagenexus:cancel_damage
```

## Example serialized rule

The rule codec uses a dispatched `"type"` field for each condition and operation.

```json
{
  "id": "examplemod:burning_strike",
  "role": "offensive",
  "phase": "base_modification",
  "priority": 500,
  "conditions": [
    {
      "type": "damagenexus:target_on_fire"
    }
  ],
  "operations": [
    {
      "type": "damagenexus:add_base_damage",
      "channel": "damagenexus:fire",
      "application_bucket": "dn_rule_base",
      "value": 4.0
    }
  ],
  "stacking": "stack",
  "trace_label": "Burning Strike"
}
```

The exact datapack resource location and reload behavior should be documented alongside the release that exposes the datapack format.
