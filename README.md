# The Unwritten Path

**A single-player, first-person fantasy RPG in early development.**

The first time you open your skill list, it’s empty. Sprint down a path or jump over a fallen log and you’ll discover Athletics. Keep using it and your proficiency can grow.

That’s the idea behind *The Unwritten Path*. I’m building the game in Godot, one region at a time, with a focus on what you can learn by exploring, experimenting, and talking to the people you meet.

## Inside the prototype

- **Skills** — Athletics is the first skill you can discover and train through use. Sprinting also draws on your stamina, so you’ll need to pace yourself.
- **Exploration** — Read scrolls to uncover local lore. Your journal keeps the entries you find and tracks collectibles in each area. Even the name of a collection stays a mystery until you find the first piece.
- **Conversations** — Greet someone and follow a highlighted topic, or type a question in your own words. Characters listen for keywords they recognize, and you can end a conversation by walking away.
- **Factions** — Press F to check your standing with local groups and see your progress within each rank.

Aldren introduces himself the first time you greet him. Elara is happy to talk shop, but her name stays a mystery until you ask “What’s your name?” Save after learning a name and you’ll still see it in the interaction prompt when you return.

## Saving your progress

The prototype checks for changes every minute. Press **F5** to quicksave, or press **Escape** to pause and choose **Save Game**. A message in the upper-right corner tells you whether the save succeeded.

**Save & Exit** closes the game as soon as saving succeeds. If saving fails, the menu stays open so you can retry. Closing the window or pressing **Alt+F4** exits without another save. Any progress since the last save will be lost.

## In design — Quests and the Journal

I’m designing quests that remember what you’ve already found. If you stumble across a clue before anyone asks for help, you may be able to tell them what you saw on your first visit.

The plan is to keep your observations and hints together under **Leads**. As you learn more, the Journal will mark finished objectives and reveal new ones. Your choices can change how a quest ends and what people say when you return.

## Development and releases

**There’s no playable public build yet.** You can follow development here and find future downloads under [Releases](https://github.com/Okerlund/UnwrittenPath-Public/releases). The game’s source code is kept private.
