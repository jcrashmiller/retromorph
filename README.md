# Retromorph

**Retromorph** is a Linux desktop transformation framework for XFCE that applies complete, cohesive interface themes across multiple system layers in a single, intentional action.

Unlike simple theme switchers, Retromorph coordinates changes to the desktop, window manager, login screen, boot splash, fonts, sounds, and supporting configuration — with clear user consent, detailed logging, and transparent system behavior.

> ⚠️ **Important Note**  
> Retromorph is published for **demonstration and documentation purposes only**.  
> It is **not distributed for general use** due to extensive historical interface references and registered trademarks used in personal, non-commercial contexts.

---

## Screenshots & Demo Media

The images below show the application main window and a companion tool for editing theme metadata.

- ![Theme selection interface](assets/screenshots/app_main_window.png)
- ![Theme metadata editor](assets/screenshots/app_theme_metadata_editor.png)
All the images below are from the **same Linux system.** They just have different themes applied to plymouth, sddm-greeter, and XFCE.
- ![Login screen Mac OS 9](assets/screenshots/macos9_02_login.png)
- ![Desktop Mac OS 9](assets/screenshots/macos9_03_desktop.png)
- ![Login screen Windows 7](assets/screenshots/windows7_03_login_enter_password.png)
- ![Desktop Windows 7](assets/screenshots/windows7_04_desktop.png)
- ![Desktop Windows For Workgroups 3.11](assets/screenshots/wfw311_03_desktop.png)
- ![Boot screen BeOS R5](assets/screenshots/beosr5_01_boot.png)
- ![Desktop BeOS R5](assets/screenshots/beosr5_03_desktop.png)
- ![Desktop Mac OS X 10.5 Leopard](assets/screenshots/macosx_leopard_03_desktop.png)

Several more themes are supported, including command line only themes via bashrc and aliases that emulate MS-DOS 6.22, Apple II, and CP/M-86.

A full end-to-end **video demonstration** will be included in this repository, showing:
- Theme selection
- Explicit reboot prompts
- Plymouth boot splash
- Login manager changes
- Final desktop state  
(all captured in a single, continuous run)

---

## What Retromorph Demonstrates

Retromorph exists to demonstrate that **deep desktop transformation can be done responsibly**, and that disparate systems can be coordinated to work together in concert.

Specifically, it shows how to:

- Apply **coordinated UI changes** across system layers
- Respect user agency when administrative privileges are required
- Clearly communicate *what will change*, *why*, and *when*
- Log all actions for transparency and auditability
- Extend a system cleanly through modular, optional components

---

## Key Capabilities

- **One-click environment transformations** for XFCE
- **Cross-layer coordination**, including:
  - XFCE desktop & panel configuration
  - Window manager themes
  - Fonts and icon sets
  - Sound event mappings
  - SDDM login screen themes
  - Plymouth boot splash themes
- **Explicit user prompts** before:
  - privileged operations
  - reboots
- **Clear terminal output and log files** describing every step taken
- **Graceful failure handling** with rollback where possible

---

## Copperfield Elements (Plugin System)

Retromorph includes a modular extension system called **Copperfield elements**.

These are optional, theme-specific plugins that apply functionality not natively bundled with XFCE, such as:

- Sound theme application
- Behavior tweaks
- Visual flourishes tied to a theme’s intent

Copperfield elements are:
- Optional
- Isolated
- Clearly declared
- User-dismissable
- Self-managing - they remove themselves when applying a different theme.
- Data driven - one element may be displayed different ways depending on the theme it is applied to.

Examples include:
- Adding right click "Run in DOS mode" file manager menu entries to launch exe files in DOSBox.
- Starting CairoDock or Plank on login
- Replacing the XFCE GUI shutdown screen with a custom script

This avoids monolithic behavior while allowing expressive, historically inspired environments.

---

## Why Retromorph Was Built

Retromorph began as an exploration inspired by existing desktop theming tools. While evaluating those tools, I identified gaps that mattered to me as a user and engineer:

- Lack of transparency during privileged operations
- No visible logging or explanation of changes
- Silent reboots without sufficient warning
- Difficulty understanding what a theme actually modifies

Rather than extending an existing project, Retromorph was written **from scratch** to explore a different philosophy:

> **Users should always know what a tool is doing, why it’s doing it, and what to expect next.**

That philosophy guided every design decision.

---

## Reboot-Aware by Design

Some changes — particularly login managers, sound subsystems, and boot visuals — **cannot be applied safely at runtime**.

Retromorph:
- Detects when a reboot is required
- Explains why
- Prompts the user to save work
- Offers a timed or manual reboot option

This behavior is intentional and documented, not hidden.

---

## Distribution & Trademark Notice

Retromorph is **not provided as a reusable end-user product**.

The project includes:
- historical interface recreations
- registered trademarks
- copyrighted visual references

For that reason:
- The repository focuses on **architecture, documentation, and demonstration**
- Code is shared to illustrate **approach and structure**, not for redistribution
- Demo media is provided instead of installable packages

---

## Who This Project Is For

This repository is intended for:

- Hiring managers evaluating system-level engineering skills
- Documentation teams reviewing transparency-first tooling
- Platform engineers interested in desktop configuration automation
- Educators discussing responsible UX for administrative tools

---

## Related Work

If you’re interested in smaller, distributable tools built on similar principles:

- **Linux Creative Suite** — curated AppPack installer framework
- **Folder Flow** — dynamic file organization via symlinks
- **Peek-A-Boo** — fast preview tooling with intelligent caching
- **Easy EXE** — automated Windows executable handling on Linux

(See GitHub profile for details.)

---

## Author

Created by **James Miller**  
Software & Documentation Engineer

Focus areas:
- Tooling transparency
- User-respectful automation
- Linux desktop systems
- Documentation that explains *why*, not just *how*

---


## License

This repository is shared for **educational and demonstrative purposes**.  
See `LICENSE` for details regarding code usage and limitations.

---

The source code for Retromorph is intentionally not published in this repository.

The project incorporates historical interface recreations and trademarked visual elements that make public redistribution inappropriate.

The underlying implementation, plugin architecture, and automation logic can be demonstrated and discussed in a live walkthrough.


