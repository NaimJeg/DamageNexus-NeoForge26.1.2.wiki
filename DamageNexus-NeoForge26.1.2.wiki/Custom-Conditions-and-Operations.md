# Custom Conditions and Operations

Mods can add serialized rule component types by implementing the public interfaces and registering codecs during `DamageNexusRegisterEvent`.

## Custom condition

A condition implements:

```java
Identifier type();
boolean test(DamageRuleContext ctx);
```

It may also override the overload that receives `RuleExecutionContext` when source information is required.

### Example: target health below a configurable ratio

```java
package com.example.examplemod.damage;

import com.mojang.serialization.Codec;
import com.mojang.serialization.MapCodec;
import com.mojang.serialization.codecs.RecordCodecBuilder;
import io.github.naimjeg.damagenexus.api.context.DamageRuleContext;
import io.github.naimjeg.damagenexus.api.rule.DamageRuleCondition;
import net.minecraft.resources.Identifier;

public record TargetHealthRatioCondition(
        float ratio
) implements DamageRuleCondition {

    public static final Identifier TYPE =
            Identifier.fromNamespaceAndPath(
                    "examplemod",
                    "target_health_ratio"
            );

    public static final MapCodec<TargetHealthRatioCondition> CODEC =
            RecordCodecBuilder.mapCodec(instance -> instance.group(
                    Codec.floatRange(0.0F, 1.0F)
                            .fieldOf("ratio")
                            .forGetter(
                                    TargetHealthRatioCondition::ratio
                            )
            ).apply(
                    instance,
                    TargetHealthRatioCondition::new
            ));

    @Override
    public Identifier type() {
        return TYPE;
    }

    @Override
    public boolean test(DamageRuleContext ctx) {
        float maxHealth = ctx.victim().getMaxHealth();

        if (maxHealth <= 0.0F) {
            return false;
        }

        return ctx.victim().getHealth() / maxHealth < ratio;
    }
}
```

Register it:

```java
event.registerCondition(
        TargetHealthRatioCondition.TYPE,
        TargetHealthRatioCondition.CODEC
);
```

Use it in Java:

```java
DamageNexusRules.offensive(id("finisher"))
        .conditionalMultiplier()
        .when(new TargetHealthRatioCondition(0.25F))
        .addGlobalPostMultiplier(0.30F)
        .build();
```

Serialized form:

```json
{
  "type": "examplemod:target_health_ratio",
  "ratio": 0.25
}
```

## Custom operation

An operation implements:

```java
Identifier type();
DamageMutationResult apply(DamageRuleContext ctx);
```

It should normally also provide:

```java
Set<DamagePhase> supportedPhases();
float stackingValue();
```

### Example: configurable late global multiplier

```java
package com.example.examplemod.damage;

import com.mojang.serialization.Codec;
import com.mojang.serialization.MapCodec;
import com.mojang.serialization.codecs.RecordCodecBuilder;
import io.github.naimjeg.damagenexus.api.context.DamageMutationResult;
import io.github.naimjeg.damagenexus.api.context.DamageRuleContext;
import io.github.naimjeg.damagenexus.api.enums.DamagePhase;
import io.github.naimjeg.damagenexus.api.rule.DamageRuleOperation;
import net.minecraft.resources.Identifier;

import java.util.Set;

public record AddLateGlobalMultiplierOperation(
        float value
) implements DamageRuleOperation {

    public static final Identifier TYPE =
            Identifier.fromNamespaceAndPath(
                    "examplemod",
                    "add_late_global_multiplier"
            );

    public static final MapCodec<AddLateGlobalMultiplierOperation> CODEC =
            RecordCodecBuilder.mapCodec(instance -> instance.group(
                    Codec.FLOAT
                            .fieldOf("value")
                            .forGetter(
                                    AddLateGlobalMultiplierOperation::value
                            )
            ).apply(
                    instance,
                    AddLateGlobalMultiplierOperation::new
            ));

    @Override
    public Identifier type() {
        return TYPE;
    }

    @Override
    public DamageMutationResult apply(
            DamageRuleContext ctx
    ) {
        return ctx.tryAddGlobalPostMultiplier(
                value,
                "examplemod:add_late_global_multiplier"
        );
    }

    @Override
    public Set<DamagePhase> supportedPhases() {
        return Set.of(
                DamagePhase.CONDITIONAL_MULTI,
                DamagePhase.GLOBAL_ADJUSTMENT
        );
    }

    @Override
    public float stackingValue() {
        return value;
    }
}
```

Register it:

```java
event.registerOperation(
        AddLateGlobalMultiplierOperation.TYPE,
        AddLateGlobalMultiplierOperation.CODEC
);
```

Use it:

```java
DamageNexusRules.offensive(id("late_bonus"))
        .globalAdjustment()
        .operation(
                new AddLateGlobalMultiplierOperation(0.15F)
        )
        .build();
```

Serialized form:

```json
{
  "type": "examplemod:add_late_global_multiplier",
  "value": 0.15
}
```

## Mutation results

Every custom operation should return the result from the context mutation method.

Possible categories are:

- applied;
- no-op;
- rejected.

Examples of rejection reasons include:

- wrong phase;
- offense or defense already locked;
- non-finite value;
- invalid bucket;
- inactive channel;
- empty source ID;
- final defense not yet calculated.

Do not convert a rejection into `APPLIED`. The result is part of DamageNexus diagnostics and contribution tracking.

## Source IDs

Mutation methods require a source ID string. Use a stable, namespaced value:

```java
"examplemod:add_late_global_multiplier"
```

Do not use dynamic object identity, translated text, or a localized display name.

## Codec design

Use bounded codecs where the domain is bounded:

```java
Codec.floatRange(0.0F, 1.0F)
```

Use `Identifier` values for registry and DamageNexus references. Validate nulls and non-finite numeric values in record constructors when the codec alone does not provide sufficient protection.

## Phase support

An empty `supportedPhases()` set means the operation reports no phase restriction. For most custom operations, explicitly return the valid phases.

This allows `DamageRuleBuilder` and validators to reject invalid combinations during setup rather than during combat.

## Type ID rules

- use your own mod namespace;
- keep the ID stable after release;
- never reuse an ID for incompatible serialized fields;
- avoid registering the same ID twice;
- register before DamageNexus freezes registration.
