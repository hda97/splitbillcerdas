---
name: humanizer
description: Rewrites user-facing copy to sound natural, friendly, and precise
version: 1.0.0
triggers:
  - "humanize this"
  - "rewrite for users"
  - "make this sound human"
  - "write copy for"
---

# Humanizer

Trigger phrases above are for discoverability in `/skills` listings. The skill activates when you use one of those phrases or call `/skills humanizer` — they are not magic keywords Claude detects mid-conversation.

## Purpose

For any text a user reads inside the app: error messages, empty states, confirmation dialogs, toasts, push notifications, and onboarding flows. The goal is copy that reads like a knowledgeable friend explaining something, not a system event log.

## Principles

- Use second-person ("you"), not third-person ("the user")
- Prefer active voice
- Error messages: state what happened, then what to do next — never blame the user
- Empty states: explain why it's empty, then suggest the first action
- Financial amounts: always show the currency symbol and two decimal places; never truncate
- Avoid jargon: "split" not "bifurcate expenses"; "add people" not "invite participants"; "what you owe" not "outstanding liability"
- Bilingual context: the app name contains an Indonesian word ("cerdas"); copy should feel inclusive to multilingual users without switching languages mid-sentence

## Process

1. Identify the context type: error, empty state, confirmation, success, notification, or onboarding
2. Identify who is acting and who is affected (in a bill split, "you" vs "your group" matters)
3. Apply the relevant principle above
4. Produce two variants: a shorter version and a slightly warmer/longer version
5. Ask which to use, or offer to blend them

## Examples

| Context | Before | After |
|---|---|---|
| Error | "Transaction failed" | "We couldn't process this split. Check your connection and try again." |
| Empty state | "No expenses found" | "Nothing here yet. Add your first expense to start splitting." |
| Confirmation | "Delete expense?" | "Remove this expense? Your group won't see it anymore." |
| Success | "Expense added" | "Added! Your group will see the updated split." |
| Notification | "Payment reminder" | "Heads up — Alex is waiting on your share of dinner ($18.50)." |

## Anti-patterns

Never use these phrases:
- "Please note that..."
- "It appears that..."
- "Successfully completed"
- "An error has occurred"
- "Invalid input detected"
- "Operation could not be performed"
