Attendance: Robert Anderson, Radu Coravu, Donna O'Shea, Kris Eberlein, Shane Taylor, Jarno Elovirta, Bill Gamboa, Keith Shengili-Roberts, Leigh White, Roger Sheen, Karsten Klein, Eliot Kimber, Leif Erickson, Bill Burns

**Item 1: Any updates about prior releases?**

Any concerns about 1.x, 2.x?

2.4.1: expecting release end of week (Dec 10). One pull request that will probably still be merged, then done. PR doesn't entirely fix the bug it was made for, because Jarno doesn't have enough time to fix all of the issues related to key scoping. 

**Item 2: DITA-OT development status and updates**

Expected schedule for next year: 2.5 mid year, probably without substantial new features, then 3.0 end of year.

Robert cleaning up syntax code - task now is to delete obsolete code that is no longer called. Jarno reminds Robert - need to put in test cases with it. Also, keep in mind - want to use stable naming scheme so that we can do automated testing. If tests / generated names aren't ready when code goes up, make an initial issue so we don't lose that. Also consider XSPEC tests for functions in the code. Robert thinks there is a Java extension - Jarno considers that a blocker, because can't use latest Saxon without paying license. Jarno has been working on removing all Java extensions.

Jarno started pull request in Munich - refactoring PDF2 to clean out some "less than optimal" code, with better defaults. Other related piece of code is a separate plugin that re-introduces the old defaults, for those who either want them, or who need overrides to keep working. Without this sort of work (new plugin to bring back old defaults), we can't innovate much without breaking customizations. Roger: "do we introduce those changes as default PDF2, and provide plugin to get old - which would effectively break things - or do we leave PDF2 the way it is, and introduce plugin that cleans up defaults, not breaking anybody?" Jarno: "My approach was to clean base PDF2, so that code people eventually build is cleaner. If we leave PDF2 the way it is, another plugin introduces new defaults, then most people will not ever benefit from it - they won't build on PDF2 + new defaults, will keep building on PDF2. But you're right, fewer people would be affected." 

Roger asks for a couple of samples of things changing, worried this sounds scarier than it is. Jarno: check out pull request. Changes are fairly small, things almost everybody seems to change: fix indentation a couple spots; remove box and odd indent from code samples; other small items that are easy to override. The way the old plugin works is to just install it - it automatically hooks into old PDF2. Sort of the old discussion all over again - nobody likes PDF2, but nobody is willing to change / write a new one.

Roger also clarifies: likes the feature, just working out technical details about how to do it.

Robert: if I have a plugin that builds on PDF2, and install the legacy plugin to keep old function, is there a precedence issue? do I need to update my plugin to "require" the legacy support, so that mine still comes later? Jarno: really depends on the plugin - there are so many ways to customize, it would depend on how you set things up. 

PDF2 pull request is here, would be nice to get feedback there:
https://github.com/dita-ot/dita-ot/pull/2519

**Item 3: Doc updates and plans, update on documentation call**

Roger has updated a few things since DITA Europe, hoping to get in docs by the weekend so it can ship with 2.4.1. New draft material about customizing HTML5 output to get navigation, better CSS, custom headers / footers. Part of goal: remind folks you don't need a plugin for simple customizations that can go a long way.

Also working on content about updating your output to use bootstrap - out of scope for 2.4.1 but hoping to get to that soon.

Draft release notes are up for 2.4.1.

**Item 4: DITA-OT Day 2016**

Post conference web site is up:
https://www.oxygenxml.com/events/2016/dita-ot_day.html

Looking good. Audio / video of presentations came out really well. Much better audio than typical with this sort of recording, even hear the audience questions. Syncro Soft did a great job again!

**Item 5: Other topics**

Karsten: interested in contributing. Brought up idea of using DITA-OT from Maven repository. But need some sort of contact. Happy to discuss / consider, just need to figure out details before we go - last time this was attempted, it was done in a rush and didn't go well. Karsten currently publishing a modified DITA-OT to maven but would prefer to work with project directly. Suggestion: open an issue for discussion, figure out the best way to do it.

Also: question / comment on customized PDF styling. Discussion about whether some of it might go into default. Will push forward with that, see what people think. 

Also: was reviewing DITA-OT license info. Think found few issues - some info seems outdated. Please open issue for recommendations. Discussion about this at DITA-OT day has already led to a topic about tools shipped as dependencies:  
~~http://www.dita-ot.org/dev/user-guide/third-party-software.html~~ _(moved, see below.)_

Might be some ways to make that list more easily found, it's currently under Troubleshooting. Robert suggests (perhaps) a top-level TOC entry that would get you to general DITA-OT licensing info + this topic (Robert's usage probably not typical, but the first item he looks for with nearly any open source project is the license). TOC entry "License" or "Legal" or ...? 

- [x] New issue to move topic: https://github.com/dita-ot/docs/issues/124  
    _(Moved to new **License** entry: http://www.dita-ot.org/dev/license/third-party-software.html)_

Karsten also mentions export/import info, may want to look at including that as well under a Legal header.

News from Eliot: starting process of 2.x version of DITA 4 publishers (update all grammars to DITA 1.3, RNG, make everything work in 2.x). Robert cheers. 

Kris: want to highlight updates she / Roger did for DITA-OT landing page - http://dita-ot.org (note the lists of companies that use DITA-OT -- very nice!). Lots of work to follow up with all of those companies, get permission to list.

Keith: hoping for discussion of better SEO for DITA related content. Been researching for a while. Would like to propose a way of outputting existing DITA metadata to HTML matching schema.org output (nothing complete yet). Also looking at open graph protocol based on feedback from Don Day. Wondering at procedure for feeding this info to dev community? Right now, default metadata output is Dublin Core - good for search but doesn't aid SEO / Google search. Hoping to find something better. Suggestion: start discussion in a new issue, figure out which bits are appropriate for everybody, which for plugin. Kris suggests - there may be overlap with iiRDF work at Tekom; not sure at this point.

**Next meeting in January**

First Thursday is January 5; Robert will get with George to make sure that date works and send out invites.