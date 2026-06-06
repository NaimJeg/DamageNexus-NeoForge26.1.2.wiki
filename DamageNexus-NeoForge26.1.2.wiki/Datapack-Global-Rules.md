# Datapack Global Rules

Global datapack rules are loaded from:

```text
data/<namespace>/damagenexus_rules/<file>.json
```

Example:

```json
{
  "id": "mymod:burning_fire_bonus",
  "role": "offensive",
  "phase": "base_modification",
  "priority": 500,
  "conditions": [
    {
      "type": "damagenexus:target_on_fire"
    }
  ],
  "operations": [
    {
      "type": "damagenexus:add_base_damage",
      "channel": "damagenexus:fire",
      "application_bucket": "dn_rule_base",
      "value": 2.0
    }
  ],
  "stacking": "stack",
  "trace_label": "Burning Fire Bonus"
}
```

Example with nested conditions:

```json
{
  "id": "mymod:anti_undead_smite",
  "role": "offensive",
  "phase": "base_modification",
  "priority": 600,
  "conditions": [
    {
      "type": "damagenexus:all_of",
      "conditions": [
        {
          "type": "damagenexus:target_entity_type_tag",
          "tag": "minecraft:undead"
        },
        {
          "type": "damagenexus:damage_channel_is",
          "channel": "damagenexus:physical"
        }
      ]
    }
  ],
  "operations": [
    {
      "type": "damagenexus:add_base_damage",
      "channel": "damagenexus:magic",
      "value": 3.0
    }
  ],
  "stacking": "unique_source",
  "stacking_group": "mymod:anti_undead"
}
```

Validation behavior:

- Empty operation lists are accepted but do nothing.
- Duplicate global rule ids are skipped after the first file.
- Unknown channel ids warn and usually fall back to `damagenexus:untyped`.
- Unknown pre-multiplier bucket ids are fatal for the rule because they would throw at runtime.
- Operation/phase mismatch rejects or skips depending on whether the operation explicitly supports the phase.

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
