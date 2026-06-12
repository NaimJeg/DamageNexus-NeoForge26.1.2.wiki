# Providers and Phase Processors

Rules are the preferred extension mechanism. Providers and phase processors exist for behavior that requires dynamic collection or lower-level phase logic.

## DamageRuleProvider

A provider supplies `RuntimeDamageRule` values for the current transaction and phase.

```java
public interface DamageRuleProvider {
    default boolean supportsPhase(DamagePhase phase) {
        return true;
    }

    void collect(
            DamageRuleContext ctx,
            DamagePhase phase,
            List<RuntimeDamageRule> out
    );
}
```

Providers are queried once per relevant phase. Implement `supportsPhase` narrowly to avoid unnecessary runtime work.

## Static provider

`StaticDamageRuleProvider` wraps one or more definitions as Java API rules.

```java
event.registerRuleProvider(
        StaticDamageRuleProvider.of(rule)
);

event.registerRuleProvider(
        StaticDamageRuleProvider.ofAll(rules)
);
```

For one rule, `event.registerGlobalRule(rule)` is simpler.

## Dynamic provider example

This provider contributes a rule only when the victim is in water.

```java
public final class WetTargetRuleProvider
        implements DamageRuleProvider {

    private static final DamageRuleDefinition RULE =
            DamageNexusRules.offensive(
                            id("wet_target_lightning")
                    )
                    .baseModification()
                    .addBaseDamage(
                            DamageChannel.LIGHTNING_ID,
                            3.0F
                    )
                    .build();

    @Override
    public boolean supportsPhase(DamagePhase phase) {
        return phase == DamagePhase.BASE_MODIFICATION;
    }

    @Override
    public void collect(
            DamageRuleContext ctx,
            DamagePhase phase,
            List<RuntimeDamageRule> out
    ) {
        if (!ctx.victim().isInWater()) {
            return;
        }

        out.add(new RuntimeDamageRule(
                RULE,
                RuleExecutionContext.javaApiRule(
                        RULE.role()
                )
        ));
    }
}
```

Register it:

```java
event.registerRuleProvider(
        new WetTargetRuleProvider()
);
```

The provider decides whether the rule exists for this transaction. The rule still owns its role, phase, priority, conditions, operations, and stacking behavior.

## Provider failure behavior

Provider collection is isolated. If a provider appends rules and then throws, its partial additions for that phase are discarded.

Depending on configuration, provider failures either:

- fail fast in strict mode; or
- log the error, skip that provider's output for the phase, and add a rejected trace entry.

Providers should still avoid exceptions in normal control flow.

## Rule execution context

`RuntimeDamageRule` includes a `RuleExecutionContext` describing where the rule came from.

Factory methods include:

```java
RuleExecutionContext.itemEquipment(...);
RuleExecutionContext.projectileSource(...);
RuleExecutionContext.entitySource(...);
RuleExecutionContext.vanillaEnchantment(...);
RuleExecutionContext.vanillaMobEffect(...);
RuleExecutionContext.datapackRule(role);
RuleExecutionContext.javaApiRule(role);
```

The execution context records details such as:

- provider type;
- source location;
- role;
- owner;
- source stack;
- equipment slot;
- source entity.

This data is important for source-aware conditions, diagnostics, and `UNIQUE_SOURCE` stacking.

## DamagePhaseProcessor

A processor performs custom logic at one phase:

```java
public interface DamagePhaseProcessor {
    void apply(DamageRuleContext ctx);
    DamagePhase phase();

    default int getPriority() {
        return PRIORITY_MOD_STANDARD;
    }

    default boolean canHandle(DamageRuleContext ctx) {
        return ctx.isManaged();
    }
}
```

## Processor example

```java
public final class FireGlobalAdjustmentProcessor
        implements DamagePhaseProcessor {

    @Override
    public void apply(DamageRuleContext ctx) {
        if (!ctx.getInitialChannel()
                .id()
                .equals(DamageChannel.FIRE_ID)) {
            return;
        }

        ctx.tryAddGlobalPostMultiplier(
                0.05F,
                "examplemod:fire_global_adjustment"
        );
    }

    @Override
    public DamagePhase phase() {
        return DamagePhase.GLOBAL_ADJUSTMENT;
    }

    @Override
    public int getPriority() {
        return PRIORITY_MOD_STANDARD;
    }
}
```

Register it:

```java
event.registerPhaseProcessor(
        new FireGlobalAdjustmentProcessor()
);
```

## Provider or processor?

Use a **rule** when the behavior can be represented as conditions plus operations.

Use a **provider** when rule availability depends on dynamic source discovery or external state.

Use a **phase processor** when the behavior is procedural, phase-wide, or cannot be represented as a rule operation.

Prefer the highest-level abstraction that can express the behavior:

```text
Rule → Provider → Phase processor
```

Lower-level integrations carry more responsibility for ordering, mutation validity, tracing, and compatibility.

## Performance guidance

Providers and processors run in combat paths.

- filter phases with `supportsPhase`;
- return early from `collect` and `apply`;
- avoid allocation when no rule will be contributed;
- cache immutable rule definitions;
- do not perform file I/O, registry scans, or expensive world searches;
- use stable source IDs;
- let DamageNexus stacking remove duplicates instead of manually mutating shared lists in unsafe ways.
