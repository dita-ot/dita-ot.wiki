Attendance: Robert Anderson, Lief Erickson, Rob Richter, Radu Coravu, Bill Burns, Roger Sheen, George Bina, Jarno Elovirta

**Item 1: Any updates about prior releases?** 

Project board for 3.5.1: https://github.com/orgs/dita-ot/projects/22

Lightweight DITA plugin has an issue with markdown output, need to fix in 3.5.1. Did not have an automated test in place for this external plugin. Our automated E2E test is running to verify each native transform type runs to completion, but it's not running against transform types installed by the Dist build from external plugins. Should add E2E test for these - perhaps only run against release and hot fix branches?

If we had a more strict API, we could do something like Rust ... every 6 weeks when it releases, it goes through every package it can find and try to compile. Hard for us because even going thru every plugin in the registry, we don't know what test files to use to test schemas, for example. Could add ability to provide test files / scripts / project files ... gets complicated with dependencies ... could be done on someone's fork rather than automated on every commit by everyone.

That plugin needs to be updated to use `<ditafileset>` instead of the older list files.

Outcomes:
* Need to automate test of all plugins that we bundle
* Consider a way to better automate testing of all found / known plugins

Other issue: Jason Fox has a new issue, relative file paths failing for PDF builds, needs investigation. 

**Item 2: DITA-OT 3.6 or 4.0 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day**

On pandemic hold

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.