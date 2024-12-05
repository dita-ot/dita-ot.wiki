Attendance: Robert Anderson, John Pashley, Radu Coravu, Julien Lacour, Lief Erickson, Jarno Elovirta, Roger Sheen, Alex Grover, Amit Siddhartha, Josh Johnson, John Kirkilis, Eric Sirois, Chris Papademetrious, Brianna Stevens-Russell, Pat Wright, 

## Item 1: Any updates about prior releases?

Patch release -- 4.2.4? https://github.com/orgs/dita-ot/projects/50

Roger looking at one pull request that had a fix for windows but not for linux -- need an additional PR to catch linux. PR came from Julien, has created a new PR for linux -- https://github.com/dita-ot/dita-ot/pull/4551

One open pull request about index terms not generated as keywords, PR was closed so won't be part of patch? From Julien - need to recreate and can try to get in.

Draft of release notes is ready, merged items are described, just need to review and pick up these last minute items that go in.

## Item 2: DITA-OT 4.3 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Ops board: https://github.com/orgs/dita-ot/projects/39

Jarno added a `help` subcommand to CLI. Discussed with Roger, who was OK with not documenting it -- docs say to use `--help` but `help` (without hyphens) is a fallback behavior that helps people who forget the hyphens. Just there as minor usability help.

Merged PR for `init` subcommand that creates a new project. Need to discuss how to describe this. It creates a bunch of files -- is that a project? A blob? A scramble? Use case is probably something like a project. Instead of just creating one type of project, it's configurable. Discussion has been active on this thread. Could also decide, if people have a layout that is great for them, how do we pitch it -- "give this project to us and we'll include your layout", or "give a mechanism to do it but companies can do their own". Right now, you can create a plugin where you define a project layout. If you install the plugin, you can use it to init a project. How people will use it remains to be seen. but should have a default or set of default layouts that we ship, to assist new users. 

## Item 3: Doc updates and plans

If not covered above...

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day 2025

...

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
