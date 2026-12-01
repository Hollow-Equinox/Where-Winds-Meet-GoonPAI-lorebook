# Where Winds Meet — RPG Source Repository

This repository is the dedicated WWM source set for the GoonPAI RPG project.

## Deployment Lorebooks

- `Deployment Lorebooks/WWM.RPG System Lorebook.json` — the self-contained WWM RPG mechanics system; **226 entries**.
- `Deployment Lorebooks/WWM.Universal Lorebook.json` — factual WWM setting reference; **209 entries**. It is not the RPG mechanics system.

## Behaviour prompts

- `Behavior Prompts/WWM.RPG Bot Behavior Prompt.txt` — current compact bot-facing behaviour prompt for the RPG deployment.
- `Behavior Prompts/WWM.User-Sided RPG Master Behavior Prompt.txt` — current expanded private user-side master prompt. It includes a personal high-power starting rule; this material is for the user's Player Character only and must not be copied into a bot System Prompt, Character Card, Creator's Notes, deployment Lorebook, NPC or canon character.

The same four source files are also maintained in the main catalogue under `Bots/Where Winds Meet/`.

## Operating rules

- Keep the RPG System Lorebook and factual Universal Lorebook separate.
- Keep the user-sided master separate from the bot-facing prompt.
- Do not add internal project revision numbers to active filenames or content.
- Do not add generic Ability/Mastery Level 20 mechanics to WWM unless the WWM source itself defines them; use WWM's own progression model.
- The routine QA scope is static source integrity and content validation. Live imports, Studio checks and runtime playtests are not routine release gates.


## Synchronization status

The four source files in this repository mirror the current files under `Bots/Where Winds Meet/` in `Hollow-Equinox/RP-Bots-Full-Catalogue`. The user-sided master includes a private, one-time high-power starting profile for the user's Player Character only. Never copy that private profile into bot prompts, Character Cards, Creator's Notes, Lorebooks, NPCs or canon characters. Keep the bot-facing prompt independent and self-contained.
