# Item Entries and Affixes

DamageNexus can store rule-bearing entries and affixes directly on an `ItemStack`.

## Data model

```text
DamageNexusItemEntries
├── List<DamageEntryDefinition> entries
└── List<DamageAffixDefinition> affixes
```

A direct entry owns rules. An affix owns one or more entries, and those entries own rules.

The data is persisted and network-synchronized through DamageNexus item data components.

## Reading item data

```java
DamageNexusItemEntries value =
        DamageNexusItemApi.get(stack);

List<DamageEntryDefinition> entries =
        DamageNexusItemApi.getEntries(stack);

List<DamageAffixDefinition> affixes =
        DamageNexusItemApi.getAffixes(stack);
```

The top-level façade also exposes:

```java
DamageNexusApi.getItemEntries(stack);
```

A null or empty stack returns `DamageNexusItemEntries.EMPTY`.

## Writing all item data

```java
DamageNexusItemApi.set(
        stack,
        new DamageNexusItemEntries(entries, affixes)
);
```

Or through the façade:

```java
DamageNexusApi.setItemEntries(stack, value);
```

Passing `null` as the value is normalized to an empty entry set.

## Clearing item data

```java
DamageNexusItemApi.clear(stack);
DamageNexusApi.clearItemEntries(stack);
```

`clear` returns whether the stack previously contained DamageNexus entry or affix components.

## Direct entry operations

```java
DamageNexusItemApi.setEntries(stack, entries);
DamageNexusItemApi.addEntry(stack, entry);
DamageNexusItemApi.removeEntry(stack, entryId);
DamageNexusItemApi.hasEntry(stack, entryId);
DamageNexusItemApi.getEntries(stack);
DamageNexusItemApi.getResolvedEntries(stack);
```

There are also predicate and namespace helpers:

```java
DamageNexusItemApi.removeEntries(stack, predicate);
DamageNexusItemApi.removeEntriesFromNamespace(stack, "examplemod");
```

Input is validated before it is stored. Invalid entries are filtered by the entry validator.

## Affix operations

```java
DamageNexusItemApi.setAffixes(stack, affixes);
DamageNexusItemApi.addAffix(stack, affix);
DamageNexusItemApi.removeAffix(stack, affixId);
DamageNexusItemApi.hasAffix(stack, affixId);
DamageNexusItemApi.getAffixes(stack);
DamageNexusItemApi.getResolvedAffixes(stack);
```

Namespace and predicate helpers are also available:

```java
DamageNexusItemApi.removeAffixes(stack, predicate);
DamageNexusItemApi.removeAffixesFromNamespace(stack, "examplemod");
```

## Creating an entry

`DamageEntryDefinition` contains:

```java
Identifier id;
DamageEntryDisplay display;
DamageEntrySlot slot;
List<DamageRuleDefinition> rules;
DamageEntryStacking stacking;
Optional<Identifier> stackingGroup;
```

Example:

```java
DamageRuleDefinition rule =
        DamageNexusRules.offensive(id("ember_edge_rule"))
                .baseModification()
                .addBaseDamage(
                        DamageChannel.FIRE_ID,
                        3.0F
                )
                .build();

DamageEntryDisplay display =
        new DamageEntryDisplay(
                DisplayText.translatable(
                        "entry.examplemod.ember_edge"
                ),
                List.of(
                        DisplayText.translatable(
                                "entry.examplemod.ember_edge.tooltip"
                        )
                ),
                Optional.empty(),
                true
        );

DamageEntryDefinition entry =
        new DamageEntryDefinition(
                id("ember_edge"),
                display,
                DamageEntrySlot.WEAPON,
                List.of(rule),
                DamageEntryStacking.UNIQUE_ENTRY,
                Optional.empty()
        );

DamageNexusItemApi.addEntry(stack, entry);
```

An entry must contain at least one rule.

## Creating an affix

`DamageAffixDefinition` contains:

```java
Identifier id;
DamageAffixDisplay display;
DamageAffixSlot slot;
DamageAffixRarity rarity;
List<DamageEntryDefinition> entries;
DamageAffixStacking stacking;
Optional<Identifier> stackingGroup;
```

Example:

```java
DamageAffixDisplay display =
        new DamageAffixDisplay(
                DisplayText.translatable(
                        "affix.examplemod.flaming"
                ),
                List.of(
                        DisplayText.translatable(
                                "affix.examplemod.flaming.tooltip"
                        )
                ),
                Optional.of(
                        DisplayText.translatable(
                                "affix.examplemod.flaming.flavor"
                        )
                ),
                true
        );

DamageAffixDefinition affix =
        new DamageAffixDefinition(
                id("flaming"),
                display,
                DamageAffixSlot.WEAPON,
                DamageAffixRarity.RARE,
                List.of(entry),
                DamageAffixStacking.UNIQUE_AFFIX,
                Optional.empty()
        );

DamageNexusItemApi.addAffix(stack, affix);
```

An affix must contain at least one entry.

## Entry slots

```text
ITEM
WEAPON
ARMOR
PROJECTILE
ENTITY
GLOBAL
```

## Affix slots

```text
ITEM
WEAPON
ARMOR
PROJECTILE
ENTITY
GLOBAL
```

The slot is descriptive metadata for source intent. Runtime source location and rule role still determine how the rule is collected and executed.

## Entry stacking

| Policy | Meaning |
|---|---|
| `STACK` | Keep every entry |
| `UNIQUE_ENTRY` | Keep one entry for an entry ID |
| `UNIQUE_GROUP` | Keep one entry for a stacking group |
| `REPLACE` | Later selected entry replaces the group value |

Use `getResolvedEntries` when you need the result after entry-level stacking resolution.

## Affix stacking

| Policy | Meaning |
|---|---|
| `STACK` | Keep every affix |
| `UNIQUE_AFFIX` | Keep one affix for an affix ID |
| `UNIQUE_GROUP` | Keep one affix for a stacking group |
| `HIGHEST_LEVEL` | Keep the highest rarity in the group |
| `REPLACE` | Later selected affix replaces the group value |

`HIGHEST_LEVEL` currently compares rarity ordinal:

```text
COMMON < UNCOMMON < RARE < EPIC < LEGENDARY < UNIQUE
```

Use `getResolvedAffixes` when you need the post-stacking set.

## Display text

`DisplayText` supports literal or translatable content.

```java
DisplayText.literal("Flaming");

DisplayText.translatable(
        "affix.examplemod.flaming"
);

DisplayText.translatableWithFallback(
        "affix.examplemod.flaming",
        "Flaming"
);
```

Entry and affix displays can include:

- a name;
- tooltip lines;
- optional flavor text;
- a flag that enables rule breakdown display.

## Materialized item data

The current item component stores concrete `DamageEntryDefinition` and `DamageAffixDefinition` values. Treat these as materialized runtime data.

Blueprint, tier, roll-range, and instance types present in the API indicate future or authoring-side affix generation work; they do not replace the current materialized component model.
