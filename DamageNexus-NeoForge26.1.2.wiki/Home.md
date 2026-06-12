# DamageNexus Wiki

DamageNexus is a NeoForge damage framework for mods and modpacks that need predictable, extensible combat calculations.

Instead of treating damage as one mutable number, DamageNexus models a damage transaction as:

1. one or more **damage channels**;
2. values assigned to **application buckets**;
3. ordered processing through **damage phases**;
4. conditional **rules** that apply typed **operations**;
5. mitigation and final override handling;
6. traceable contributions from vanilla mechanics, items, affixes, datapacks, and Java integrations.

The framework is intended primarily for mod developers and modpack authors. It provides a common model for adding elemental damage, conversion, multipliers, resistance, mitigation, item affixes, and custom damage logic without independently replacing the full vanilla damage path.

## Start here

- [[Core Concepts]]
- [[Damage Pipeline and Ordering]]
- [[Registration Lifecycle]]
- [[Building Rules with Java]]
- [[Conditions and Operations]]
- [[Item Entries and Affixes]]
- [[Custom Conditions and Operations]]
- [[Providers and Phase Processors]]
- [[Diagnostics and Best Practices]]

## Public API overview

The main entry points are:

| Class | Purpose |
|---|---|
| `DamageNexusApi` | Registration and top-level item access |
| `DamageNexusRegisterEvent` | Registration window for integrations |
| `DamageNexusRules` | Creates offensive, defensive, or role-neutral rule builders |
| `DamageRuleBuilder` | Fluent construction of validated rules |
| `DamageNexusConditions` | Built-in condition factories |
| `DamageNexusOperations` | Built-in operation factories |
| `DamageNexusItemApi` | Reads and modifies item entries and affixes |
| `DamageRuleContext` | Read-only transaction state plus controlled mutation methods |
| `DamageRuleProvider` | Dynamically contributes runtime rules |
| `DamagePhaseProcessor` | Adds custom processing to a pipeline phase |

## Stability notice

This wiki describes the current source snapshot. DamageNexus is under active development, so package names, data formats, and extension points may change between releases.
