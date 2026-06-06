# Core Concepts

## Managed damage

DamageNexus only fully processes **managed** damage. A rule-facing context exposes `ctx.isManaged()` so external processors can skip damage sources that DamageNexus did not reconstruct or own.

As a user of the public API, assume:

- Use `DamagePhaseProcessor.canHandle(ctx)` to filter applicability.
- Use rule conditions when possible instead of manually checking everything inside custom processors.
- Avoid mutating vanilla damage directly outside the DamageNexus pipeline unless the integration is intentionally compatibility-only.

---

## Damage channels

A **channel** is the semantic type of damage. Built-in channel identifiers currently include:

```text
damagenexus:untyped
damagenexus:physical
damagenexus:fire
damagenexus:cold
damagenexus:lightning
damagenexus:magic
damagenexus:wither
damagenexus:kinetic
damagenexus:poison
```

Channels are runtime objects with dense indexes:

```java
public record DamageChannel(Identifier id, int index)
```

For Java usage, use channel identifiers in public API calls:

```java
DamageChannel.PHYSICAL_ID
DamageChannel.FIRE_ID
DamageChannel.MAGIC_ID
```

For datapacks, define additional channels under:

```text
data/<namespace>/damagenexus_channels/<file>.json
```

Example:

```json
{
  "channel": "mymod:radiant",
  "trigger_tags": [
    "mymod:is_radiant"
  ],
  "resistance_attribute": "mymod:radiant_resistance",
  "affected_by_armor": false,
  "priority": 100
}
```

Field meaning:

| Field | Required | Meaning |
|---|---:|---|
| `channel` | Yes | The channel id to register. |
| `trigger_tags` | No | Damage type tags that cause incoming vanilla damage to resolve to this channel. |
| `resistance_attribute` | No | Attribute id used as this channel’s resistance rating. |
| `affected_by_armor` | No | Whether armor mitigation applies. Default: `true`. |
| `priority` | No | Higher priority channels match first when multiple tags apply. |

Unknown channel ids resolve to `damagenexus:untyped` at runtime. This is intentional as a compatibility fallback, but you should still treat unknown-channel warnings as content errors.

---

## Application buckets

A **bucket** describes the source/application category of a damage amount. It controls which later systems may affect that amount.

Common buckets:

| Bucket | Typical use |
|---|---|
| `vanilla_melee_base` | Vanilla attack damage plus Strength/Weakness bridge. |
| `vanilla_melee_enchantment` | Vanilla melee enchantment delta such as Sharpness/Smite-style contribution. |
| `vanilla_weapon_special` | Vanilla special weapon damage such as mace/spear-style bonus. |
| `vanilla_projectile_base` | Vanilla projectile base damage. |
| `vanilla_projectile_enchantment` | Projectile enchantment contribution. |
| `vanilla_projectile_crit_bonus` | Vanilla projectile critical bonus. |
| `vanilla_other_base` | Fall, fire tick, explosion, magic, environment, and other non-melee/non-projectile vanilla damage. |
| `dn_rule_base` | Normal flat damage added by DamageNexus rules. |
| `dn_true_damage` | True damage. Bypasses generic channel/global pre multipliers, post multipliers, armor, and resistance. |

Use `dn_rule_base` for ordinary added rule damage. Use `dn_true_damage` only when you deliberately want a post-style bonus that is not mitigated.

---

## Phases

DamageNexus phases are ordered:

| Phase | Purpose | Typical operations |
|---|---|---|
| `base_modification` | Add flat damage before scaling. | `add_base_damage`, `add_true_damage` |
| `type_scaling` | Convert or scale by damage type/channel. | `convert_damage`, `gain_extra_damage`, pre multipliers |
| `critical_hit` | Critical-hit scaling. | pre multipliers |
| `conditional_multi` | Conditional offensive multipliers. | channel/global pre or post multipliers |
| `global_adjustment` | Final offensive adjustment before defense locks. | channel/global pre or post multipliers |
| `mitigation_setup` | Adjust defensive state before mitigation calculation. | temporary resistance, mitigation, armor effectiveness |
| `final_override` | Last-stage final event amount override/cancel. | `override_final_damage`, `cancel_damage` |

Phase choice matters. A rule is invalid or skipped if an operation does not support the selected phase.

---

## Rules

A **rule** is:

```java
public record DamageRuleDefinition(
    Identifier id,
    DamageRuleRole role,
    DamagePhase phase,
    int priority,
    List<DamageRuleCondition> conditions,
    List<DamageRuleOperation> operations,
    DamageRuleStacking stacking,
    Optional<Identifier> stackingGroup,
    Optional<String> traceLabel
)
```

Conceptually:

- `id`: stable id for debugging, stacking, duplicate checks, and display attribution.
- `role`: `OFFENSIVE`, `DEFENSIVE`, or `ANY`.
- `phase`: pipeline phase where this rule runs.
- `priority`: higher priority runs earlier within the same phase.
- `conditions`: all must pass unless you use `any_of` / `all_of` / `not` composition.
- `operations`: mutations applied when conditions pass.
- `stacking`: how duplicate or related rules are resolved.
- `stacking_group`: optional grouping key for cross-rule stacking.
- `trace_label`: optional friendly diagnostic label.

Roles:

| Role | Meaning |
|---|---|
| `offensive` | Runs from attacker/source-side rule contexts. |
| `defensive` | Runs from target/defender-side rule contexts. |
| `any` | May run in either runtime role. |

Stacking policies:

| Policy | Meaning |
|---|---|
| `stack` | Always keep the rule. |
| `unique_source` | Keep only one rule per stacking group, phase, role, and runtime source. |
| `highest_value` | Keep highest `operation.stackingValue()`. |
| `lowest_value` | Keep lowest `operation.stackingValue()`. |
| `replace` | Later selected rule replaces prior rule in the same group. |

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
