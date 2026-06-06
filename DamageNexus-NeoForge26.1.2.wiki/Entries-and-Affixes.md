# Entries and Affixes

## Why entries exist

Rules are raw executable behavior. Entries are the display/gameplay wrapper around one or more rules.

Use entries when you want an item to say:

> “Flame Edge: +2 fire damage against burning targets”

instead of exposing a bare rule id.

Affixes are higher-level wrappers around entries, intended for rolled modifiers, rarity, loot systems, tempering, reforging, or dungeon rewards.

Current item data components:

```text
damagenexus:damage_entries
damagenexus:damage_affixes
```

The item API exposes:

```java
DamageNexusApi.getItemEntries(stack);
DamageNexusApi.setItemEntries(stack, entries);
DamageNexusApi.clearItemEntries(stack);
```

The lower-level item API also supports:

```java
DamageNexusItemApi.getEntries(stack);
DamageNexusItemApi.getResolvedEntries(stack);
DamageNexusItemApi.setEntries(stack, entries);
DamageNexusItemApi.addEntry(stack, entry);
DamageNexusItemApi.removeEntry(stack, entryId);
DamageNexusItemApi.hasEntry(stack, entryId);

DamageNexusItemApi.getAffixes(stack);
DamageNexusItemApi.getResolvedAffixes(stack);
DamageNexusItemApi.setAffixes(stack, affixes);
DamageNexusItemApi.addAffix(stack, affix);
DamageNexusItemApi.removeAffix(stack, affixId);
DamageNexusItemApi.hasAffix(stack, affixId);
```

## Entry structure

```java
public record DamageEntryDefinition(
    Identifier id,
    DamageEntryDisplay display,
    DamageEntrySlot slot,
    List<DamageRuleDefinition> rules,
    DamageEntryStacking stacking,
    Optional<Identifier> stackingGroup
)
```

Entry slots:

```text
item
weapon
armor
projectile
entity
global
```

Entry stacking:

| Policy | Meaning |
|---|---|
| `stack` | Keep every entry. |
| `unique_entry` | Keep first entry per exact entry id. |
| `unique_group` | Keep first entry per stacking group. |
| `replace` | Replace previous entry in the same stacking group. |

## Affix structure

```java
public record DamageAffixDefinition(
    Identifier id,
    DamageAffixDisplay display,
    DamageAffixSlot slot,
    DamageAffixRarity rarity,
    List<DamageEntryDefinition> entries,
    DamageAffixStacking stacking,
    Optional<Identifier> stackingGroup
)
```

Affix rarity:

```text
common
uncommon
rare
epic
legendary
unique
```

Affix stacking:

| Policy | Meaning |
|---|---|
| `stack` | Keep every affix. |
| `unique_affix` | Keep first affix per exact affix id. |
| `unique_group` | Keep first affix per stacking group. |
| `highest_level` | Keep highest-rarity affix in the same group. |
| `replace` | Replace previous affix in the same stacking group. |

## Java example: attach an entry to an item

```java
DamageRuleDefinition fireRule =
        DamageNexusRules.offensive(id("flame_edge_rule"))
                .baseModification()
                .targetOnFire()
                .addBaseDamage(DamageChannel.FIRE_ID, 2.0f)
                .build();

DamageEntryDefinition flameEdge =
        new DamageEntryDefinition(
                id("flame_edge"),
                new DamageEntryDisplay(
                        DisplayText.literal("Flame Edge"),
                        List.of(DisplayText.literal("+2 fire damage against burning targets")),
                        Optional.empty(),
                        true
                ),
                DamageEntrySlot.WEAPON,
                List.of(fireRule),
                DamageEntryStacking.UNIQUE_ENTRY,
                Optional.empty()
        );

DamageNexusItemApi.addEntry(stack, flameEdge);
```

## Java example: attach an affix

```java
DamageAffixDefinition scorching =
        new DamageAffixDefinition(
                id("scorching"),
                new DamageAffixDisplay(
                        DisplayText.literal("Scorching"),
                        List.of(DisplayText.literal("Adds a fire-damage entry.")),
                        Optional.empty(),
                        true
                ),
                DamageAffixSlot.WEAPON,
                DamageAffixRarity.RARE,
                List.of(flameEdge),
                DamageAffixStacking.HIGHEST_LEVEL,
                Optional.of(id("elemental_prefix"))
        );

DamageNexusItemApi.addAffix(stack, scorching);
```

---

---

[[Home|Home]] | [[Core Concepts|Core-Concepts]] | [[Public API|Public-API]] | [[Usage Patterns|Usage-Patterns-and-Checklist]]
