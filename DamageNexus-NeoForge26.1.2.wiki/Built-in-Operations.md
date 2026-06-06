# Built-in Operations

Use `DamageNexusOperations` directly, or use builder methods.

| Java helper | JSON type | Supported phase(s) | Main fields |
|---|---|---|---|
| `addBaseDamage(channel, value)` | `damagenexus:add_base_damage` | `base_modification` | `channel`, `value`, optional `application_bucket` |
| `addTrueDamage(channel, value)` | `damagenexus:add_true_damage` | `base_modification` | `channel`, `value` |
| `addChannelPreMultiplier(channel, value)` | `damagenexus:add_channel_pre_multiplier` | `type_scaling`, `critical_hit`, `conditional_multi`, `global_adjustment` | `channel`, `value`, optional `pre_multiplier_bucket` |
| `addGlobalPreMultiplier(value)` | `damagenexus:add_global_pre_multiplier` | `type_scaling`, `critical_hit`, `conditional_multi`, `global_adjustment` | `value`, optional `pre_multiplier_bucket` |
| `addChannelPostMultiplier(channel, value)` | `damagenexus:add_channel_post_multiplier` | `conditional_multi`, `global_adjustment` | `channel`, `value` |
| `addGlobalPostMultiplier(value)` | `damagenexus:add_global_post_multiplier` | `conditional_multi`, `global_adjustment` | `value` |
| `convertDamage(from, to, ratio)` | `damagenexus:convert_damage` | `type_scaling` | `from_channel`, `to_channel`, `ratio` |
| `gainExtraDamage(basedOn, to, ratio)` | `damagenexus:gain_extra_damage` | `type_scaling` | `based_on_channel`, `to_channel`, `ratio` |
| `addTemporaryResistance(channel, value)` | `damagenexus:add_temporary_resistance` | `mitigation_setup` | `channel`, `value` |
| `addChannelMitigation(channel, value)` | `damagenexus:add_channel_mitigation` | `mitigation_setup` | `channel`, `value` |
| `addGlobalMitigation(value)` | `damagenexus:add_global_mitigation` | `mitigation_setup` | `value` |
| `multiplyArmorEffectiveness(value)` | `damagenexus:multiply_armor_effectiveness` | `mitigation_setup` | `value` |
| `overrideFinalDamage(value)` | `damagenexus:override_final_damage` | `final_override` | `value` |
| `cancelDamage()` | `damagenexus:cancel_damage` | all phases by default | optional `source` |

Multiplier values are additive multiplier values:

```text
0.25  = +25%
-0.20 = -20%
```

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
