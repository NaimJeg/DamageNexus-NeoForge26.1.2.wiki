# DamageNexus Wiki

> **Status:** Draft for the latest uploaded source snapshot.  
> **Scope:** Concepts and API usage. Internal implementation details, full datapack reference, client tooltip polish, compatibility notes, and balancing formulas can be expanded later.

---

## Pages

- [[Home|Home]]
- [[Core Concepts|Core-Concepts]]
- [[Public API Entry Points|Public-API]]
- [[Java Rule API|Java-Rule-API]]
- [[Built-in Conditions|Built-in-Conditions]]
- [[Built-in Operations|Built-in-Operations]]
- [[Datapack Global Rules|Datapack-Global-Rules]]
- [[Entries and Affixes|Entries-and-Affixes]]
- [[Custom Rule Providers|Custom-Rule-Providers]]
- [[Custom Conditions|Custom-Conditions]]
- [[Custom Operations|Custom-Operations]]
- [[Phase Processors|Phase-Processors]]
- [[Rule-Facing Context|Rule-Facing-Context]]
- [[Pre-Multiplier Buckets|Pre-Multiplier-Buckets]]
- [[Usage Patterns and Checklist|Usage-Patterns-and-Checklist]]

## What DamageNexus Is

DamageNexus is a damage-pipeline framework for NeoForge. It replaces ad-hoc damage hooks with a structured combat pipeline built around:

- **Damage channels**: semantic damage types such as `physical`, `fire`, `magic`, `poison`, or custom datapack-defined channels.
- **Application buckets**: where a damage amount came from, and which vanilla/DN scaling rules are allowed to affect it.
- **Phases**: ordered processing stages such as base modification, type scaling, critical hit, mitigation setup, and final override.
- **Rules**: declarative or Java-defined combat modifiers made from conditions and operations.
- **Entries and affixes**: item-facing wrappers around rules, intended for equipment stats, randomized modifiers, tempering, loot, and tooltip display.
- **Providers**: runtime sources that collect rules from items, projectiles, datapacks, Java API registrations, or future entity/effect integrations.

The main design goal is not “one more damage event handler.” It is a stable API layer where other systems can describe damage behavior without bypassing the same ordering, validation, logging, channel conversion, mitigation, and tooltip model.

---
