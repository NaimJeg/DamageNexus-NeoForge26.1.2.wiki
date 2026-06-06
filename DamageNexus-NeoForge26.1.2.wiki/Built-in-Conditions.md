# Built-in Conditions

Use `DamageNexusConditions` directly, or use the shortcuts on `DamageRuleBuilder`.

| Java helper | JSON type | Main fields |
|---|---|---|
| `always()` | `damagenexus:always` | none |
| `allOf(...)` | `damagenexus:all_of` | `conditions` |
| `anyOf(...)` | `damagenexus:any_of` | `conditions` |
| `not(...)` | `damagenexus:not` | `condition` |
| `critical()` | `damagenexus:is_critical` | none |
| `targetOnFire()` | `damagenexus:target_on_fire` | none |
| `damageChannelIs(channel)` | `damagenexus:damage_channel_is` | `channel` |
| `attackerHealthBelow(ratio)` | `damagenexus:attacker_health_below` | `threshold` |
| `attackerHealthAbove(ratio)` | `damagenexus:attacker_health_above` | `threshold` |
| `targetHealthBelow(ratio)` | `damagenexus:target_health_below` | `threshold` |
| `targetHealthAbove(ratio)` | `damagenexus:target_health_above` | `threshold` |
| `attackerHasEffect(effect)` | `damagenexus:attacker_has_effect` | `effect` |
| `targetHasEffect(effect)` | `damagenexus:target_has_effect` | `effect` |
| `damageTypeIs(id)` | `damagenexus:damage_type_is` | `damage_type` |
| `damageTypeTag(tag)` | `damagenexus:damage_type_tag` | `tag` |
| `targetEntityTypeIs(id)` | `damagenexus:target_entity_type_is` | `entity_type` |
| `attackerEntityTypeIs(id)` | `damagenexus:attacker_entity_type_is` | `entity_type` |
| `targetEntityTypeTag(tag)` | `damagenexus:target_entity_type_tag` | `tag` |
| `attackerEntityTypeTag(tag)` | `damagenexus:attacker_entity_type_tag` | `tag` |
| `targetMobCategoryIs(category)` | `damagenexus:target_mob_category_is` | `category` |
| `attackerMobCategoryIs(category)` | `damagenexus:attacker_mob_category_is` | `category` |
| `targetIsBoss()` | `damagenexus:target_is_boss` | none |
| `attackerIsBoss()` | `damagenexus:attacker_is_boss` | none |

`damageSourceTag(...)` exists as a legacy alias. Prefer `damageTypeTag(...)`.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
