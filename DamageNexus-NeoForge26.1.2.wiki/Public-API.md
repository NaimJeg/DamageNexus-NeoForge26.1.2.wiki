# Public API Entry Points

## Main API

```java
DamageNexusApi.registerCondition(id, codec);
DamageNexusApi.registerOperation(id, codec);
DamageNexusApi.registerRuleProvider(provider);
DamageNexusApi.registerGlobalRule(rule);
DamageNexusApi.registerPreMultiplierBucket(id);
DamageNexusApi.registerPhaseProcessor(processor);

DamageNexusApi.getItemEntries(stack);
DamageNexusApi.setItemEntries(stack, entries);
DamageNexusApi.clearItemEntries(stack);
```

Use these APIs for external integration. Prefer this over reaching into registries directly.

---

## Registration event

DamageNexus fires:

```java
DamageNexusRegisterEvent
```

during DamageNexus common setup, after built-in pre-multiplier buckets are registered and before the bucket registry is frozen.

Listen on the **NeoForge game event bus**, not your mod event bus.

Example:

```java
@EventBusSubscriber(modid = MyMod.MODID, bus = EventBusSubscriber.Bus.GAME)
public final class MyDamageNexusIntegration {
    private MyDamageNexusIntegration() {}

    @SubscribeEvent
    public static void onDamageNexusRegister(DamageNexusRegisterEvent event) {
        event.registerGlobalRule(MyRules.BURNING_BONUS);
    }
}
```

Use this event when you need to register:

- custom rule conditions;
- custom rule operations;
- custom pre-multiplier buckets;
- global Java rules;
- rule providers;
- phase processors.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
