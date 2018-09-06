Attendance: George Bina, Radu Coravu, John Pashley, Robert Anderson, Shane Taylor, Jarno Elovirta, Roger Sheen, Bill Gamboa, Frank Wegman, 

**Item 1: Any updates about prior releases?**

Whether / when to expect another 3.1 hotfix (3.1.3)? Still a couple months from the next release so should probably at least create the branch. Robert has encountered a couple of issues that are generally minor. If in 3 weeks we decide the fixes are too trivial we can just remove the branch and cherry pick them to `develop`. With next release nearing, if branch is still open at our next call, probably time to release or close.

**Item 2: DITA-OT 3.next Development status and updates**

3.2 project board: https://github.com/orgs/dita-ot/projects/5

Not too long left, if you have any new features planned, this is the month to implement and get feedback.

Big feature recently merged from Jarno for plugin registry. Fairly simple idea. New repository is open named [registry](https://github.com/dita-ot/registry). It's basically a place to store JSON files with metadata about our plugins. Includes dependency information, versions, download URL, checksum, etc. Going with this, `dita` command in the future can query that registry (or other configured registries) to download and install plugins. Example: instead of something like `dita --install URL` you can use a plugin ID like `dita --install org.dita.html5`. 

* Roger asks about DITA-OT build: for the moment our build still uses the same gradle setup, it could in the future be updated to use this command to download and install core plugins.
* Extended discussion about what goes in the actual registry. Core DITA-OT plugins? Those from known people? Allow pull requests from anyone? If anyone can submit their plugin to registry via pull request, we can use a pull request template to make sure people provide the best info. 
* Long term, plan is to have a web UI for the registry.
* Radu asks: if you don't know what is in the registry, can you somehow find out what is available? Not big support for command line at this point but info is all in registry. Radu points out: how does this provide more publicity if people don't know my plugin ID? If they know it, they can already use; if they don't, they won't find.
* Could have the command line at least give people the registry URL?
* Nervous about ending up with an entire registry client as part of this, but could have a way to just query "What are the plugins that are available". Don't want to go from "list plugins" to "list info about this plugin" and so on. For example, NPM doesn't give you any info about packages, you get that from the website.
* Discussion about plugin IDs and aliases. Who wins if two people want to claim the alias `myhtml`? First one in gets it. Probably want to reserve the aliases that correspond to today's core transform types. What about the plugin ID? We explain it today as a convention, but could make that a rule for anything in the registry. Should probably come up with any rules / best practices before it's demoed at DITA-OT Day.
* Robert speculates about what sorts of things will get submitted. What about the trivial "morse code" transform type that was created as a tutorial, vs really big / cool / useful ones. Roger points out that trivial isn't necessarily bad and many could still be useful; also the value of a registry like this grows as more are added / as it gets more attention.

**Item 3: Doc updates and plans, update on documentation call**

Homebrew install instructions: https://www.dita-ot.org/dev/topics/installing-via-homebrew.html

**Item 4: DITA-OT Day 2018**

https://www.oxygenxml.com/events/2018/dita-ot_day.html

Have 31 people registered outside of the core organizers; should work on promotion. Will be sharing final agenda within another week, also provides opportunity for advertising / promotion.

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.