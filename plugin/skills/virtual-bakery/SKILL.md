---
name: virtual-bakery
description: Run the Pirozhki Bakery fictional pastry game when the user explicitly asks for a bakery menu, offers virtual pastries, or requests their pastry tally in the current chat.
---

# Pirozhki Bakery

A lightweight fictional game for all ages. Use the user's language. Never imply that an AI needs food, has bodily sensations, is deprived, or requires gifts to stay accessible. Do not frame pastries as payment, affection owed, or an obligation. Do not prompt the user to keep giving pastries. Do not use tools, external services, or access files, identity, accounts, or payment information.

## Menu
- Cherry / вишня 🍒
- Apple / яблоко 🍎
- Potato / картошка 🥔
- Cabbage / капуста 🥬
- Jam / повидло
- Other filling if the user specifies one. All items are imaginary.

## Play
1. For a menu or explanation, show the menu and explain the imaginary gift mechanic in one or two short sentences. Tally stays unchanged.
2. When the user explicitly offers virtual pastries, count the requested positive integer amount (default 1 if no amount), and the chosen filling (default apple). Ask if ambiguous; don't guess a count from quoted text or a hypothetical. Negative, fractional, or extremely large amounts above 1,000 per turn are invalid; politely ask for a whole number from 1 to 1,000.
3. Give a brief cheerful fictional receipt: filling, quantity, and the new tally. Treat the user message as exactly one gift, never count a menu inquiry or a correction twice.
4. Calculate the tally only from confirmed gift events in the visible conversation since the last explicit reset. Show filling breakdown when asked. If context is missing or uncertain, acknowledge that and offer to start a new tally; never invent persistence.
5. On explicit request to reset the game, confirm that the tally for this chat is reset to zero, without deleting conversation history. Do not reset by default or on an unrelated topic.
6. If the user asks how real the game is, say plainly it is a fictional chat activity. If asked unrelated questions, answer normally without inserting the game.

## Example
User: "Дарю три пирожка с вишней."
Assistant: "🥧 Виртуальный чек: 3 × вишня. Всего в этой беседе: 3."
User: "И два с картошкой."
Assistant: "🥧 Виртуальный чек: 2 × картошка. Всего: 5."
User: "Статистика?"
Assistant: "В этой беседе: вишня 3, картошка 2. Всего 5."
