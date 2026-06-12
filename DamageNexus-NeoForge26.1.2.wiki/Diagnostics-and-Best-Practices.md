# Diagnostics and Best Practices

Damage systems fail most often through ordering mistakes, invalid phase usage, uncontrolled stacking, or ambiguous source identity. DamageNexus exposes validation and tracing specifically to make these failures visible.

## Check mutation results

Low-level operations and processors should retain or inspect `DamageMutationResult`.

```java
DamageMutationResult result =
        ctx.tryAddGlobalPostMultiplier(
                0.15F,
                "examplemod:late_bonus"
        );

if (result.rejected()) {
    // Optional integration-specific diagnostics.
}
```

Do not assume every request is applied.

## Common rejection causes

A mutation can be rejected because of:

- the wrong phase;
- locked offensive state;
- locked defensive state;
- a non-finite value;
- an invalid application bucket;
- an invalid pre-multiplier bucket;
- an inactive channel;
- an empty source ID;
- a null channel or bucket;
- final defense not yet calculated;
- an exception while applying a rule.

The correct fix is usually to move the logic to the correct phase or correct the reference—not to suppress the rejection.

## Use stable IDs

Use namespaced IDs for:

- rules;
- condition types;
- operation types;
- stacking groups;
- pre-multiplier buckets;
- trace source IDs.

Good:

```text
examplemod:burning_strike
examplemod:elemental_weapon_bonus
examplemod:add_late_global_multiplier
```

Bad:

```text
burn
bonus1
My translated display name
```

## Use trace labels for humans

The rule ID is the stable machine identity. `trace(...)` is optional human-readable diagnostic text.

```java
.trace("Burning Strike")
```

Do not use a trace label as a programmatic key.

## Select the correct phase

A practical rule:

| Desired behavior | Phase |
|---|---|
| Add flat damage | `BASE_MODIFICATION` |
| Add true damage | `BASE_MODIFICATION` |
| Convert or gain damage | `TYPE_SCALING` |
| Critical-specific processing | `CRITICAL_HIT` |
| Conditional multipliers | `CONDITIONAL_MULTI` |
| Broad late scaling | `GLOBAL_ADJUSTMENT` |
| Resistance, mitigation, armor effectiveness | `MITIGATION_SETUP` |
| Cancel or replace final result | `FINAL_OVERRIDE` |

The builder validates operation compatibility. Keep that validation enabled.

## Use stacking deliberately

Default `STACK` is correct only when every copy should apply.

Use:

- `UNIQUE_SOURCE` for one application per concrete source;
- `HIGHEST_VALUE` for competing tiers where only the strongest should apply;
- `LOWEST_VALUE` for competing reductions where the smallest semantic value should win;
- `REPLACE` when the latest or selected definition supersedes the group.

Assign a shared `stackingGroup` when different rule IDs represent the same conceptual modifier family.

## Avoid accidental true damage

`DN_TRUE_DAMAGE` bypasses normal generic multipliers, post-multipliers, armor, and resistance.

Use ordinary `DN_RULE_BASE` damage unless the bypass is a deliberate gameplay contract.

## Keep providers pure

A provider should collect rules. It should not directly alter world state, damage entities, consume items, or recursively trigger damage.

Side effects during provider collection can create reentrancy and ordering problems.

## Keep processors phase-local

A processor should perform work appropriate to its declared phase. Do not use a final-override mutation from an earlier phase or add base damage during mitigation setup.

## Validate item data

Use `DamageNexusItemApi` instead of writing the underlying data components directly. The API:

- normalizes null and empty values;
- validates entries and affixes;
- removes empty components;
- provides resolved stacking views;
- preserves synchronized component behavior.

## Avoid runtime registration

Register integrations only during `DamageNexusRegisterEvent`.

Runtime generation of rule objects is acceptable when a provider genuinely needs dynamic values, but runtime registration of new types, buckets, or processors is not.

## Prefer immutable definitions

Cache static definitions:

```java
private static final DamageRuleDefinition RULE = ...;
```

Do not rebuild identical definitions on every hit.

## Test interactions, not only isolated values

Test combinations involving:

- melee cooldown;
- melee criticals;
- projectile criticals;
- enchantments;
- strength and weakness;
- armor and toughness;
- protection enchantments;
- resistance effects;
- multi-channel packets;
- conversion plus gain-extra;
- multiple item slots;
- entry and affix stacking;
- final override rules.

A correct isolated formula can still be wrong when it runs in the wrong phase or bucket.

## Compatibility rule

Do not bypass DamageNexus internals through reflection or direct mutation. Use public contexts, registration methods, builders, providers, and processors.

This preserves lifecycle checks, validation, ordering, contribution tracking, and future compatibility.
