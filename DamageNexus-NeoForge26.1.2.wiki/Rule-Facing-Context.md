# Rule-Facing Context

Rules and processors see:

```java
public interface DamageRuleContext
        extends DamageContextView, DamageMutationContext {
}
```

Important view methods:

```java
ctx.isManaged();
ctx.attacker();
ctx.victim();
ctx.source();
ctx.damageId();
ctx.getInitialChannel();
ctx.hasActiveDamageInChannel(channel);
ctx.currentPhase();
ctx.isCritical();
ctx.isDamageCancelled();
```

Important mutation methods:

```java
ctx.tryAddBaseDamage(channel, bucket, value, sourceId);
ctx.tryAddChannelPreMultiplier(channel, bucketId, value, sourceId);
ctx.tryAddApplicationPreMultiplier(bucket, bucketId, value, sourceId);
ctx.tryAddGlobalPreMultiplier(bucketId, value, sourceId);
ctx.tryAddChannelPostMultiplier(channel, value, sourceId);
ctx.tryAddGlobalPostMultiplier(value, sourceId);
ctx.tryConvertDamage(from, to, ratio, sourceId);
ctx.tryGainExtraDamage(from, to, ratio, sourceId);
ctx.tryAddTrueDamage(channel, value, sourceId);
ctx.tryMultiplyArmorEffectiveness(multiplier, sourceId);
ctx.tryAddTemporaryResistance(channel, rating, sourceId);
ctx.tryAddChannelMitigation(channel, reductionPercent, sourceId);
ctx.tryAddGlobalMitigation(reductionPercent, sourceId);
ctx.tryOverrideFinalDamage(amount, sourceId);
ctx.tryCancelDamage(sourceId);
```

Mutation methods return `DamageMutationResult`, not `void`. Check the result in procedural integrations if failure matters.

Common rejection reasons include wrong phase, offense/defense lock, non-finite value, invalid bucket, inactive channel, null channel, defense not calculated, or rule exception.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
