Attendance: Robert Anderson, Jarno Elovirta, Radu Coravu, Frank Wegmann, John Pashley, Lief Erickson, Rob Richter, Roger Sheen, Greg Wait, John Kirkilis

## Item 1: Any updates about prior releases?

Any patches planned or other concerns about 3.5?

3.5.4 is released. 

## Item 2: DITA-OT 3.6 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Jarno lately working on Saxon 10 adoption. Problem: implementation of XSLT 3, which no longer has recoverable errors (it updates to try/catch). So updating Saxon 10 works, BUT, if you try to open a file that doesn't exist (to get link text for example), it's a fatal error and stops the build. Currently no way around it. Jarno asked about it in Stack Overflow, and Michael Kay says no way around it. Cannot update to Saxon 10.2 until we either migrate to XSLT 3.0 (thus breaking any plugin that relies on recoverable errors) or wait until Saxon implements an option to allow recoverable errors. May be able to update in DITA-OT 4.0 but don't want to update now, potentially breaking plugins.

PR #[3507](https://github.com/dita-ot/dita-ot/pull/3507) Ignore non-input maps after merge: current processing keeps extra maps around but doesn't do anything with them. Can eat up processing time, unlikely to be helping anything. But possible some people might be relying on them? Hard to imagine how those would be used effectively. Seems like a good idea to remove.

PR #[3516](https://github.com/dita-ot/dita-ot/pull/3516) add org.xmlresolver: existing resolver works but not easy to extend, would be nice to take new one and use it in new ways. For example current doesn't give you a way to hook into phase where they read the catalog. If you want to run OT from a Jar file, you'd want to do that. But, new catalog has issues (a few bugs), also, Ant assumes that catalog support comes from the Apache resolver so we'd have to hook those together. Probably should take off the current project board, not trivial and not worth it right now. Lot of plugins use the XSLT / resolver functions of native Ant which would cause problems unless we hook them together better. 

Issue #[3439](https://github.com/dita-ot/dita-ot/pull/3439) In Memory Store: continued to work on this. Now the .job.xml file is also in memory, so effectively temp directory is empty. Sort of works? Not sure how to go forward. Merge as preview feature? Split into another plugin (but dev is more of a pain due to CLASSPATHs). Note: with SSDs being so fast, the performance improvement isn't huge. Will probably plan to ship as preview feature. Activated by property, so could be set in a project file or on CLI. 

Issue #[3286](https://github.com/dita-ot/dita-ot/pull/3286) multiple input files: decision was to do first step, support multiple input topics but not multiple input maps. Pushes the "how do you handle multiple root maps" question for later. 

For those interested in helping with any of the above items please contact Jarno (add comments on the issue).

Change added in the last few days: moved Dublin Core metadata generation into a plugin. Need to decide whether it's bundled by default (thus no change). One vote on the call for not including the DC plugin by default, because it had revealed internal author names in the DC.Creator meta tag. Will go with that plan for now; Roger will doc the method for restoring, just install the plugin.

## Item 3: Doc updates and plans

- Lief's PRs merged for 3.5.4 (videos & _Release Notes_ history)
- PRs to preserve metadata waiting for review since last month
  - Preserve page description metadata  
    https://github.com/dita-ot/org.dita-ot.html/pull/10
  - Render page description metadata  
    https://github.com/dita-ot/website/pull/423
- WIP for 3.6
  - Lint docs with Vale  
    https://github.com/dita-ot/docs/pull/284
    - Use becomes practical now that Vale can ignore content by class 
    - Need to check status of IBM Style Guide implementation
    - See checklist in the PR
      - Switching tools for Git hooks, `precise-commits` no longer maintained
      - [Sample Travis scripts](https://medium.com/@jdkato/the-vale-workflow-3b709fa39212)
  - Format docs source files with Prettier  
    https://github.com/dita-ot/docs/pull/308  
    - Few changes due in `<coderef>` line-range references, fixed
    - Current WIP available in deploy preview  
      https://preview-pr-308--dita-ot.netlify.app/
  - Considering classless style frameworks for distribution docs
    - Reduce/replace custom CSS code
  - Need to start considering "release highlight" reel for the eventual 3.6 docs.

## Item 4: Other topics

DITA 2.0 features we might want to consider? Could add a CSS token for new hardware domain and that one would be "implemented". New audio/video elements should be straightforward. Robert will check the list for others.

## Item 5: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.