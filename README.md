# Gather Manager v3.0 (Optimized & Enhanced)

## 🚀 Version 3.0 Release

This release delivers major bug fixes, performance optimizations, and improved gather consistency for modern modded Rust servers.

---

## 📦 Changelog (v3.0)

### 🔧 Fixes
- Fixed dispenser scaling not applying correctly (Tree / Ore / Flesh)
- Fixed inconsistent animal harvesting behaviour
- Fixed excavator tickrate targeting incorrect entity type
- Fixed incorrect default comparison for excavator timing
- Fixed multiple hidden logic issues in gather handling

### ⚡ Performance Improvements
- Removed repeated LINQ `.Single()` calls in hot paths
- Eliminated exception-based logic flow
- Reduced memory allocations during gather events
- Optimized dictionary lookups
- Improved item lookup handling

### 🧠 Improvements
- Clean separation between:
  - Gather rate (per-hit output)
  - Dispenser scaling (node capacity)
- Improved consistency across all gather systems
- Better support for 5x–10x servers

---

## 📌 Overview

Gather Manager allows full control over resource gathering rates across all systems:

- Trees, ore nodes, animals
- Ground pickups
- Quarry output
- Excavators
- Survey charges

---

## ⚙️ Features

- Per-resource multipliers
- Wildcard support (*)
- Separate systems for:
  - Dispensers
  - Pickups
  - Quarry
  - Excavator
  - Survey
- Full admin control via commands

---

## 💬 Commands

/gather  
gather.rate <type> <resource> <multiplier>  
dispenser.scale <type> <multiplier>  
quarry.tickrate <seconds>  
excavator.tickrate <seconds>  

---

## ⚙️ Recommended 5x Setup

Use:
- GatherResourceModifiers = 5x
- GatherDispenserModifiers = 1x

This ensures clean, predictable gathering without double-scaling.

---

## ⚡ Performance

This version is optimized for:
- High population servers
- Heavy plugin stacks
- Minimal overhead

---

## 🔧 Installation

Place plugin in:
oxide/plugins/

Reload:
oxide.reload GatherManager

---

## 🙏 Credits

Original Plugin:
Ryan / Mughisi  
https://umod.org/plugins/gather-manager

Optimized Version:
Milestorme

---

## 📄 License

Modified version of the original plugin.
All original credit belongs to the original author.
