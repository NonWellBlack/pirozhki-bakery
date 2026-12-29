# 🥧 Pirozhki Bakery

<p align="center"><img src="plugin/assets/pastry.svg" width="160" alt="Golden pastry with cherries"></p>

A tiny virtual bakery for AI chats. Offer imaginary pirozhki, choose a filling, and keep a playful tally in the current conversation.

**Features**
- Cherry, apple, potato, cabbage, jam and custom fillings.
- Short fictional gift receipts and a per-conversation tally.
- No required API keys, external services, executable code, or local file access.

## Try it

> Угощаю тебя тремя пирожками с вишней!

> Give the chat two apple pirozhki.

> Show my bakery tally.

## Download

[Get Pirozhki Bakery 1.0.0 (ZIP)](dist/Pirozhki-Bakery-1.0.0.zip)

The ZIP contains a portable skills-only plugin. It is not yet listed in the official ChatGPT plugin directory. For local Codex testing, add this repository as a marketplace with `codex plugin marketplace add NonWellBlack/pirozhki-bakery`, then install `pirozhki-bakery@pirozhki-market` from the plugin browser. Availability depends on your client and plan.

The public edition stores nothing outside the active chat. Its tally may be unavailable when context is lost. No actual food, feelings, purchases or changes to model capabilities are involved.

## Source

- [Skill](plugin/skills/virtual-bakery/SKILL.md)
- [Manifest](plugin/plugin.json)
- [Pastry icon](plugin/assets/pastry.svg)

Made for a little fun. 🍒
