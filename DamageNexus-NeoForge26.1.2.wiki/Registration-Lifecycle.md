# Registration Lifecycle

DamageNexus has a bounded registration window. Conditions, operations, providers, pre-multiplier buckets, global rules, and external phase processors must be registered during that window.

## Registration sequence

During common setup, DamageNexus performs the following sequence:

1. bake configuration;
2. enter the registering lifecycle state;
3. register built-in pre-multiplier buckets;
4. post `DamageNexusRegisterEvent` on `NeoForge.EVENT_BUS`;
5. freeze the bucket registry;
6. freeze public registration;
7. bootstrap built-in providers;
8. run startup checks;
9. clear pipeline caches;
10. enter the running state.

Calls made after registration is frozen are rejected.

## Event bus

`DamageNexusRegisterEvent` is posted on the NeoForge game bus, not the mod event bus.

Attach the listener early, normally from your mod constructor:

```java
import io.github.naimjeg.damagenexus.api.event.DamageNexusRegisterEvent;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.common.NeoForge;

public final class ExampleMod {
    public ExampleMod(IEventBus modBus) {
        NeoForge.EVENT_BUS.addListener(
                ExampleDamageNexusIntegration::onDamageNexusRegister
        );
    }
}
```

The `modBus` remains available for your own deferred registers, but the DamageNexus integration listener belongs on `NeoForge.EVENT_BUS`.

## Registration callback

```java
import io.github.naimjeg.damagenexus.api.event.DamageNexusRegisterEvent;

public final class ExampleDamageNexusIntegration {
    private ExampleDamageNexusIntegration() {
    }

    public static void onDamageNexusRegister(
            DamageNexusRegisterEvent event
    ) {
        event.registerGlobalRule(ExampleRules.BURNING_STRIKE);
    }
}
```

## Available registration methods

```java
event.registerCondition(id, codec);
event.registerOperation(id, codec);
event.registerPreMultiplierBucket(id);
event.registerRuleProvider(provider);
event.registerGlobalRule(rule);
event.registerPhaseProcessor(processor);
```

The equivalent static methods are exposed through `DamageNexusApi`, but using the event instance makes the required lifecycle explicit.

## Registering a global rule

A global rule is validated and wrapped in a `StaticDamageRuleProvider`.

```java
private static void onDamageNexusRegister(
        DamageNexusRegisterEvent event
) {
    event.registerGlobalRule(
            DamageNexusRules.offensive(id("burning_strike"))
                    .baseModification()
                    .targetOnFire()
                    .addBaseDamage(DamageChannel.FIRE_ID, 4.0F)
                    .build()
    );
}
```

A global rule is available to every managed transaction, subject to its role, phase, conditions, and stacking policy.

## Registering several static rules

Use `StaticDamageRuleProvider` when registering a collection:

```java
event.registerRuleProvider(
        StaticDamageRuleProvider.ofAll(List.of(
                ExampleRules.BURNING_STRIKE,
                ExampleRules.EXECUTIONER,
                ExampleRules.FIRE_GUARD
        ))
);
```

## Registering custom serialized types

A custom condition or operation requires:

1. an implementation;
2. a stable namespaced type ID;
3. a `MapCodec`;
4. registration during the event.

```java
event.registerCondition(
        TargetHealthRatioCondition.TYPE,
        TargetHealthRatioCondition.CODEC
);

event.registerOperation(
        AddLateGlobalMultiplierOperation.TYPE,
        AddLateGlobalMultiplierOperation.CODEC
);
```

After registration, the dispatch codec can decode objects whose `"type"` field matches the registered ID.

## Registering a custom provider

```java
event.registerRuleProvider(new ExampleRuleProvider());
```

Providers are called at runtime and may contribute rules based on the current context. Registration itself must still occur during the event.

## Registering a phase processor

```java
event.registerPhaseProcessor(new ExampleGlobalAdjustmentProcessor());
```

Processors are lower-level than rules. Prefer rules unless the behavior cannot be expressed through conditions and operations.

## Do not register at runtime

Do not call registration methods from:

- combat events;
- item-use callbacks;
- commands;
- datapack reload callbacks;
- client setup;
- arbitrary static initialization that may occur after common setup.

Runtime code should use already registered rules, providers, processors, and item data.
