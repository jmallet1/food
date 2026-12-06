# food

A personal meal-planning agent. Claude runs it, following the instructions in
[`CLAUDE.md`](CLAUDE.md); I chat with it from the Claude app on my phone.

## What it does
- **Finds and saves recipes**: it searches the web for ideas that fit, or saves
  links, text or photos I send, to `recipes/`.
- **Builds the shopping list**: I pick the week's recipes, it lists the ingredients,
  I tell it what I already have, and it replies with what to buy.

## Using it from my phone
Open Claude Code on the web (claude.ai/code) in the Claude app and start a session
on this repo. The agent commits and pushes changes to recipes so
the next session sees them.
