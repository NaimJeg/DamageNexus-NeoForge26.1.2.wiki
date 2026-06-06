# Usage Patterns and Checklist

## Recommended Usage Patterns

### Use global datapack rules when

- the rule is pure content/balance;
- no custom Java state is needed;
- datapack users should be able to modify it.

### Use Java global rules when

- the rule is static but generated or registered by a mod;
- you want compile-time construction through `DamageNexusRules`.

### Use item entries when

- an item has a visible stat or gameplay modifier;
- the modifier should appear in tooltips;
- the modifier should move with the stack.

### Use affixes when

- a loot/tempering/reforging system adds a rolled modifier;
- rarity matters;
- several entries should be grouped as one displayed modifier.

### Use rule providers when

- rules are derived from runtime systems;
- the source is not naturally an item component;
- rules depend on another mod’s state.

### Use phase processors when

- rules and operations are not enough;
- you need procedural access to pipeline state;
- you are implementing a new mechanic at the framework layer.

---

## Practical Design Notes

- Do not expose raw rules directly to players when an entry or affix would communicate the mechanic better.
- Keep rule ids stable. Changing ids affects stacking, diagnostics, and compatibility.
- Prefer `stacking_group` for rules/entries/affixes that should conflict across multiple ids.
- Use `unique_source` for item-like effects where two distinct slots should remain distinct but duplicate effects from the same source should collapse.
- Use `highest_value` / `lowest_value` only when `stackingValue()` accurately represents effect strength.
- Use `DamageChannel.*_ID` constants for built-in channels instead of string literals in Java.
- Use `Identifier.fromNamespaceAndPath(namespace, path)` in this codebase.
- Use `DamageNexusRegisterEvent` for DamageNexus extension registration. Do not register pre-multiplier buckets after common setup.
- Treat `cancel_damage` and `override_final_damage` as last-resort operations. Prefer normal additive, multiplier, conversion, and mitigation operations first.
- For custom operations, always declare `supportedPhases()` unless the operation is intentionally valid in every phase.
- For custom conditions, use the overload with `RuleExecutionContext` when behavior depends on the actual runtime source item, slot, owner, projectile, or provider type.

---

## Minimal Integration Checklist

1. Add DamageNexus as a compile/runtime dependency.
2. Subscribe to `DamageNexusRegisterEvent` on the NeoForge game bus.
3. Register custom conditions/operations/buckets/providers/processors there.
4. Use `DamageNexusRules` + `DamageNexusConditions` + `DamageNexusOperations` for Java rules.
5. Use `DamageNexusItemApi` or `DamageNexusApi.setItemEntries` for stack-bound entries/affixes.
6. Put global datapack rules under `data/<namespace>/damagenexus_rules/`.
7. Put damage channel definitions under `data/<namespace>/damagenexus_channels/`.
8. Test with debug trace enabled when adding new operations or phase processors.

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
