# 8‑But MightyController - GUI v2 Overview

A quick tour of the first major interface redesign from the initial proof-of-concept (**v1**) into the polished, workflow‑centric **v2**.

---

## Side‑by‑Side Comparison

| Prototype v1 | Refined v2 |
|--------------|-----------|
| ![GUI v1](https://github.com/user-attachments/assets/2ce57635-a48e-4c76-abfc-d8149f1d6840) | ![GUI v2](https://github.com/user-attachments/assets/495c45dd-e19d-416c-8032-3f51c62e2967) |

> **ℹ️ Heads‑up:** The simulator and waveform viewer under the hood are **unchanged**. v2 is a UI‑level refresh with debug options added aimed at streamlining the beginner workflow and making writing programs easier.

---

## Why the Redesign?

- **Clarity & Focus** - Decouples build controls from the scrolling console so key actions stay visible.  
- **Console Usage** - V1 had a very small console window that made debugging harder, V2 provides a more capable console window.
- **On‑boarding** - *Quick Run* demo drop‑down and context‑aware buttons guide newcomers.  
- **Accessibility** - Larger click targets, improved contrast, and full‑keyboard navigation.  
- **Extensibility** - The two‑pane layout leaves room for future tools (disassembler, memory watch) without clutter.  

---

## What’s New at a Glance

| Area | v1 | **v2** |
|------|----|--------|
| **Layout** | Single‑column stack | Two‑pane — controls ↔ console |
| **Quick Run** | None | Sample selector + **Run** |
| **Action Buttons** | Always active | Greyed out until prerequisites met |
| **Debug Options** | None | Individual checkboxes and presets (*None / Basic / Full*) |
| **Max Cycles** | Hard‑coded constant (1000) | Adjustable |
| **Theme** | Default Qt widgets | Flat design, rounded corners, high contrast |
| **Window** | Fixed size | Fully resizable (720 p ➜ ultrawide) |
