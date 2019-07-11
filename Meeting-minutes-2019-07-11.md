Attendance: John Pashley, Jarno Elovirta, Bill Gamboa, Radu, Roger, Lief, Frank Wegmann, Kris

**Item 1: Any updates about prior releases?**

https://github.com/orgs/dita-ot/projects/16

3.3.3 patch with a few small items. Has been open about a month so should probably call it and ship. Includes a late update from LwDITA plugin that stops treating format="html" as HDITA.

Discussion about the different parsers in that plugin; markdown vs mdita (mdita tries to limit to official MDITA format), htmlReader vs hditaReader (same).

**Item 2: DITA-OT 3.4 Development status and updates**

3.4 project board: https://github.com/orgs/dita-ot/projects/12

Radu comments: several people having issues with branch filtering + relationship tables, key scoping. Also questions about how to handle binary resources when you have branch filtering.

Jarno would like to close out the support for project files - have github ticket for project files. Haven't had time to work on it lately (it's basically feature complete). Ready to close it? Robert / Roger think yes - unlikely to get more feedback by leaving it open, calling it "early support" and let people start using is the best way to get feedback. Already tested with our docs and worked out a few issues so works at that level. 

Roger brings up indexing issues. Reason that interests us now - Lief has been working on indexing docs, which has raised several of the issues, many of which are now open as defects in our tracker. In particular issue https://github.com/dita-ot/dita-ot/issues/3042 - should be fixed if we can, the current result is incorrect.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day 2019**

...

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
