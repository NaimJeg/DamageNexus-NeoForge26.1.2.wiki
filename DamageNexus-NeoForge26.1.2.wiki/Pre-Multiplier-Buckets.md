# Pre-Multiplier Buckets

Pre-multiplier buckets allow multiple additive multipliers to be grouped before they are applied. Built-in bucket ids include:

```text
damagenexus:crit_damage
damagenexus:physical_damage
damagenexus:fire_damage
damagenexus:cold_damage
damagenexus:lightning_damage
damagenexus:magic_damage
damagenexus:poison_damage
damagenexus:wither_damage
damagenexus:kinetic_damage
damagenexus:generic_damage

damagenexus:vanilla_difficulty
damagenexus:vanilla_special_attack
damagenexus:vanilla_spear_stab
damagenexus:vanilla_spear_charge
damagenexus:vanilla_spear_attack
damagenexus:vanilla_player_attack
damagenexus:vanilla_projectile
```

Register custom buckets during `DamageNexusRegisterEvent`:

```java
public static int MY_BUCKET = -1;

@SubscribeEvent
public static void onDamageNexusRegister(DamageNexusRegisterEvent event) {
    MY_BUCKET = event.registerPreMultiplierBucket(id("my_bucket"));
}
```

After this registration window, the bucket registry is frozen.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
