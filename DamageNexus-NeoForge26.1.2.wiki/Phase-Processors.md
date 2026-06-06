# Phase Processors

Use a `DamagePhaseProcessor` when rule operations are not expressive enough and you need procedural logic inside the pipeline.

```java
public final class MyProcessor implements DamagePhaseProcessor {
    @Override
    public DamagePhase phase() {
        return DamagePhase.GLOBAL_ADJUSTMENT;
    }

    @Override
    public int getPriority() {
        return DamagePhaseProcessor.PRIORITY_MOD_STANDARD;
    }

    @Override
    public boolean canHandle(DamageRuleContext ctx) {
        return ctx.isManaged();
    }

    @Override
    public void apply(DamageRuleContext ctx) {
        if (!ctx.hasActiveDamageInChannel(
                new DamageChannel(DamageChannel.FIRE_ID, -1)
        )) {
            return;
        }

        ctx.tryAddGlobalPostMultiplier(
                0.10f,
                "mymod:fire_global_adjustment"
        );
    }
}
```

Register:

```java
event.registerPhaseProcessor(new MyProcessor());
```

Priority rule:

```text
Higher priority runs earlier inside the same phase.
```

Use processors sparingly. Prefer data-driven rules for ordinary item stats and balance content.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
