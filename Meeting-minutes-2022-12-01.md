Attendance: Radu Coravu, Robert Anderson, John Pashley, Frank Wegmann, Chris Papademetrious, Lief Erickson, Kris Eberlein, Jarno Elovirta, John Kirkilis

## Item 1: Any updates about prior releases?

Status and plans around 4.0.1: https://github.com/orgs/dita-ot/projects/37

## Item 2: DITA-OT 4.1 Development status and updates

Project board: https://github.com/orgs/dita-ot/projects/36/

Probably aiming for earlier than usual release, because of a few things we'd like to get out
* FOP library update
* LwDITA / MDITA updates that we know are coming quickly, but cannot go into a hotfix
* Incremental enhancements to PDF theme plugin, increasing the list of elements you can style
* Updating Saxon would be nice - probably continue using apache XML resolver rather than the new one, we have a dependency on the Apache one due to the Ant XML catalog use
* Not sure about any required new features for project files. 
* John K asks about possibly contributing some local enhancements; suggest opening issues to describe them
* Could consider extracting XHTML into its own repo, given that we are not really doing any maintenance of it at this point
* Even better, should move htmlhelp into its own repo; no active developer currently has a machine with the compiler that can test the full path to CHM. Jarno expecting to make that update.

Ops board: https://github.com/orgs/dita-ot/projects/39
* New board to track basic operational work for the project
* Current item in to-do column is to fix our homebrew release, which (today) requires a manual step that Roger has been running post-release.

## Item 3: Doc updates and plans

If not covered above...

## Item 4: DITA-OT Day 2022 follow-up

* John K - went to Nokia headquarters after the conference. Met with open source evangelist, discussed ways to help out. Several potential ideas to help out with testing, fixing, adding unit tests, validating rendered output, etc. Look at other open source projects to see what they do to get new people interested, contributing, passionate about the project. Some more formal structure might make it easier for corporations to understand / consider supporting.
* Chris would love to see something more official for a contribution path
* The most active developers today are still doing it as part-time / hobby work, which makes it difficult to think about setting up a foundation - a lot of work just to do that. But without it, we have the issue that some people / companies don't view it as a thing to contribute to.
* Kris notes that there has been discussion of a foundation for DITA, but it would stand outside of OASIS so could cover both spec editors and dita-ot contributors (and potentially other community efforts).


## Item 5: Other topics

...

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
