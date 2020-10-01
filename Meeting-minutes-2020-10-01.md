Attendance: Robert Anderson, Jarno Elovirta, Radu Coravu, Frank Wegmann, John Pashley, Lief Erickson, Rob Richter, Roger Sheen, Greg Wait

**Item 1: Any updates about prior releases?**

Any patches planned or other concerns about 3.5?

3.5.4 is out. 

**Item 2: DITA-OT 3.6 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Jarno lately working on Saxon 10 adoption. Problem: implementation of XSLT 3, which no longer has recoverable errors (it updates to try/catch). So updating Saxon 10 works, BUT, if you try to open a file that doesn't exist (to get link text for example), it's a fatal error and stops the build. Currently no way around it. Jarno asked about it in Stack Overflow, and Michael Kay says no way around it. Cannot update to Saxon 10.2 until we either migrate to XSLT 3.0 (thus breaking any plugin that relies on recoverable errors) or wait until Saxon implements an option to allow recoverable errors. May be able to update in DITA-OT 4.0 but don't want to update now, potentially breaking plugins.

Issue #3507 Ignore non-input maps after merge: current processing keeps extra maps around but doesn't do anything with them. Can eat up processing time, unlikely to be helping anything. But possible some people might be relying on them? Hard to imagine how those would be used effectively. Seems like a good idea to remove.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: Other topics**

...

**Item 5: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.