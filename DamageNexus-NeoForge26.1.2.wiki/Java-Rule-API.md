# Java Rule API

## Build a simple offensive rule

```java
public final class MyRules {
    private static Identifier id(String path) {
        return Identifier.fromNamespaceAndPath("mymod", path);
    }

    public static final DamageRuleDefinition BURNING_BONUS =
            DamageNexusRules.offensive(id("burning_fire_bonus"))
                    .baseModification()
                    .priority(500)
                    .targetOnFire()
                    .addBaseDamage(DamageChannel.FIRE_ID, 2.0f)
                    .stack()
                    .trace("Burning Fire Bonus")
                    .build();
}
```

Register it:

```java
@SubscribeEvent
public static void onDamageNexusRegister(DamageNexusRegisterEvent event) {
    event.registerGlobalRule(MyRules.BURNING_BONUS);
}
```

This rule:

- runs offensively;
- runs in `base_modification`;
- requires the target to be burning;
- adds 2 fire damage in the normal `dn_rule_base` bucket.

---

## Build a defensive resistance rule

```java
public static final DamageRuleDefinition FIRE_GUARD =
        DamageNexusRules.defensive(id("fire_guard"))
                .mitigationSetup()
                .priority(500)
                .damageChannelIs(DamageChannel.FIRE_ID)
                .addTemporaryResistance(DamageChannel.FIRE_ID, 20.0f)
                .uniqueSource()
                .stackingGroup(id("fire_guard"))
                .build();
```

Use `mitigationSetup()` for defensive rating, mitigation, or armor-effectiveness operations.

---

## Convert part of one channel into another

```java
public static final DamageRuleDefinition FLAME_SPLIT =
        DamageNexusRules.offensive(id("flame_split"))
                .typeScaling()
                .priority(500)
                .damageChannelIs(DamageChannel.PHYSICAL_ID)
                .convertDamage(
                        DamageChannel.PHYSICAL_ID,
                        DamageChannel.FIRE_ID,
                        0.30f
                )
                .build();
```

`convertDamage(from, to, ratio)` moves part of an existing channel into another channel. Use `gainExtraDamage` if you want to create bonus damage based on an existing channel without removing the original amount.

---

## Add true damage

```java
public static final DamageRuleDefinition EXECUTE =
        DamageNexusRules.offensive(id("execute"))
                .baseModification()
                .targetHealthBelow(0.25f)
                .addTrueDamage(DamageChannel.PHYSICAL_ID, 4.0f)
                .build();
```

True damage uses the `dn_true_damage` behavior. Do not use it for normal bonus damage unless bypassing mitigation is intended.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
