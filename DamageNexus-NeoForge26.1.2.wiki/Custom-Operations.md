# Custom Operations

An operation must implement:

```java
public interface DamageRuleOperation {
    Identifier type();
    DamageMutationResult apply(DamageRuleContext ctx);

    default float stackingValue() {
        return 0.0f;
    }

    default Set<DamagePhase> supportedPhases() {
        return Set.of();
    }
}
```

Example:

```java
public record AddVoidDamageOperation(float value)
        implements DamageRuleOperation {

    public static final MapCodec<AddVoidDamageOperation> CODEC =
            RecordCodecBuilder.mapCodec(instance -> instance.group(
                    Codec.FLOAT.fieldOf("value")
                            .forGetter(AddVoidDamageOperation::value)
            ).apply(instance, AddVoidDamageOperation::new));

    @Override
    public Identifier type() {
        return id("add_void_damage");
    }

    @Override
    public DamageMutationResult apply(DamageRuleContext ctx) {
        return ctx.tryAddBaseDamage(
                DamageChannel.MAGIC_ID,
                DamageApplicationBucket.DN_RULE_BASE,
                value,
                "mymod:add_void_damage"
        );
    }

    @Override
    public Set<DamagePhase> supportedPhases() {
        return Set.of(DamagePhase.BASE_MODIFICATION);
    }

    @Override
    public float stackingValue() {
        return value;
    }
}
```

Register:

```java
event.registerOperation(id("add_void_damage"), AddVoidDamageOperation.CODEC);
```

Datapack usage:

```json
{
  "type": "mymod:add_void_damage",
  "value": 3.0
}
```

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
