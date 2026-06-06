# Custom Rule Providers

Use a provider when rules are not naturally stored as global rules or item components.

```java
public final class MyRuleProvider implements DamageRuleProvider {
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
        if (!ctx.isManaged()) {
            return;
        }

        DamageRuleDefinition rule =
                DamageNexusRules.offensive(id("provider_rule"))
                        .baseModification()
                        .addBaseDamage(DamageChannel.PHYSICAL_ID, 1.0f)
                        .build();

        out.add(new RuntimeDamageRule(
                rule,
                RuleExecutionContext.javaApiRule(DamageRuleRole.OFFENSIVE)
        ));
    }
}
```

Register:

```java
event.registerRuleProvider(new MyRuleProvider());
```

Use a provider for:

- rules derived from custom capabilities/attachments;
- temporary runtime systems;
- integrations with other mods;
- entity-level or status-effect-level rules not represented as item entries.

Do not use a provider just to attach item stats. Prefer entries/affixes for item stats.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
