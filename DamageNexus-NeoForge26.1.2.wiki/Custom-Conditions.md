# Custom Conditions

A condition must implement:

```java
public interface DamageRuleCondition {
    Identifier type();
    boolean test(DamageRuleContext ctx);

    default boolean test(
        DamageRuleContext ctx,
        RuleExecutionContext executionContext
    ) {
        return test(ctx);
    }
}
```

Example:

```java
public record TargetBelowYCondition(int y) implements DamageRuleCondition {
    public static final MapCodec<TargetBelowYCondition> CODEC =
            RecordCodecBuilder.mapCodec(instance -> instance.group(
                    Codec.INT.fieldOf("y").forGetter(TargetBelowYCondition::y)
            ).apply(instance, TargetBelowYCondition::new));

    @Override
    public Identifier type() {
        return id("target_below_y");
    }

    @Override
    public boolean test(DamageRuleContext ctx) {
        return ctx.victim() != null && ctx.victim().blockPosition().getY() < y;
    }
}
```

Register:

```java
event.registerCondition(id("target_below_y"), TargetBelowYCondition.CODEC);
```

Datapack usage:

```json
{
  "type": "mymod:target_below_y",
  "y": 40
}
```

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
