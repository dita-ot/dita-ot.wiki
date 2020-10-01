Attendance: Robert Anderson, Jarno Elovirta, Radu Coravu, Frank Wegmann, John Pashley, Lief Erickson, Rob Richter, Roger Sheen, Greg Wait, John Kirkilis

**Item 1: Any updates about prior releases?**

Any patches planned or other concerns about 3.5?

3.5.4 is out. 

**Item 2: DITA-OT 3.6 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Jarno lately working on Saxon 10 adoption. Problem: implementation of XSLT 3, which no longer has recoverable errors (it updates to try/catch). So updating Saxon 10 works, BUT, if you try to open a file that doesn't exist (to get link text for example), it's a fatal error and stops the build. Currently no way around it. Jarno asked about it in Stack Overflow, and Michael Kay says no way around it. Cannot update to Saxon 10.2 until we either migrate to XSLT 3.0 (thus breaking any plugin that relies on recoverable errors) or wait until Saxon implements an option to allow recoverable errors. May be able to update in DITA-OT 4.0 but don't want to update now, potentially breaking plugins.

Issue #3507 Ignore non-input maps after merge: current processing keeps extra maps around but doesn't do anything with them. Can eat up processing time, unlikely to be helping anything. But possible some people might be relying on them? Hard to imagine how those would be used effectively. Seems like a good idea to remove.

Issue #3516 add org.xmlresolver: existing resolver works but not easy to extend, would be nice to take new one and use it in new ways. For example current doesn't give you a way to hook into phase where they read the catalog. If you want to run OT from a Jar file, you'd want to do that. But, new catalog has issues (a few bugs), also, Ant assumes that catalog support comes from the Apache resolver so we'd have to hook those together. Probably should take off the current project board, not trivial and not worth it right now. Lot of plugins use the XSLT / resolver functions of native Ant which would cause problems unless we hook them together better. 

Issue #3439 In Memory Store: continued to work on this. Now the .job.xml file is also in memory, so effectively temp directory is empty. Sort of works? Not sure how to go forward. Merge as preview feature? Split into another plugin (but dev is more of a pain due to CLASSPATHs). Note: with SSDs being so fast, the performance improvement isn't huge. Will probably plan to ship as preview feature. Activated by property, so could be set in a project file or on CLI. 

Issue #3286 multiple input files: decision was to do first step, support multiple input topics but not multiple input maps. Pushes the "how do you handle multiple root maps" question for later. 

For those interested in helping with any of the above items please contact Jarno.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: Other topics**

...

**Item 5: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.