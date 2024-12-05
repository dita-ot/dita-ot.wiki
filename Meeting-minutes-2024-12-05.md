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

Merged PR for `init` subcommand that creates a new project. Need to discuss how to describe this. It creates a bunch of files -- is that a project? A blob? A scramble? Use case is probably something like a project. Instead of just creating one type of project, it's configurable. Discussion has been active on this thread. Could also decide, if people have a layout that is great for them, how do we pitch it -- "give this project to us and we'll include your layout", or "give a mechanism to do it but companies can do their own". Right now, you can create a plugin where you define a project layout. If you install the plugin, you can use it to init a project. How people will use it remains to be seen. but should have a default or set of default layouts that we ship, to assist new users. This is all based on ideas in Oxygen -- they have "project template".

Also working on bookmap support for themes, but not finished.

Rebased `validate` subcommand -- a subcommand that runs transformation without generating output, it just reports if it found errors or warnings. Realized that `validate` is a very technical term and we should probably call it `check` instead. Not exactly linting, but could add one in there as well. Just a short-hand to check whether content has issues. 

Discussion of "alias" behavior for plugins -- shorthand that gets you another type. Should this be documented / available? That was not the intent -- the real intent was so that if someone typed in `pdf` they would get the `pdf2` plugin. Have not really considered impact of wider availability, it's not meant for renaming and doesn't handle other aspects of plugins. Not a good solution for handling renamed plugins.

## Item 3: Doc updates and plans

Not much update - wondering about bookmap theme support, have a bunch of potential cases to consider, particular discussion around parts. Not sure what to do with content in a `<part>` for styling purposes, often it's just a title. So really need examples of how parts would be styled, before we can offer config options for styling them.

Issue comes up if you want to use the same theme for book with parts, and for books without. For example have 3 types of TOC ... the TOC with whole book, the TOC for a part, and the TOC that can list everything in a chapter. If we base TOC / organization on just heading levels, it becomes hard to manage those types of TOC.

## Item 4: DITA-OT Day 2025

Have about 30 people registered. Ready to publish preliminary agenda, but room for others if they are able to contribute. 

Discussion about overall schedule - might be good to leave some extra time at end for discussion after the sessions are over - allow people to socialize / discuss. We have room until 6, so aim to end at 5:30, give people time to either leave early or stay and chat.

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
