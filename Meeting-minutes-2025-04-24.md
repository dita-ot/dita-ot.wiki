Attendance: Robert, John Pashley, Brianna Stevens-Russell, Jarno Elovirta, Eliot Kimber, Roger Sheen, Frank Wegmann, Will MacLean, Lief Erickson, Sean Hocum, Kerry Langford, Radu Coravu, Josh Johnson, John Kirkilis, Peter Shepton

## Item 1: Any updates about prior releases?

Released 4.3.1 earlier in the month. 

Have a few small items that could go in a 4.3.2 but nothing planned yet.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Couple things on Next project board already. One is stacktrace CLI option; instead of always printing Java stack trace with fatal error, we now skip that by default, but can turn on. Expectation is that most of our users are not interested in the full stack trace, but plugin developers may still be. Also, stack traces can leak information about systems, so nice to have it hidden by default.

Also adding new option to support multiple deliverables on the command line.

Robert hoping to help out on a couple of DITA 2.0 items, hardware domain and navtitle support.

* JSON logging option is in progress -- will output log as json, which is easier to parse. Currently log messages not particularly consistent, have to be parsed as text and overly-complex regular expressions. 
* PR isn't finished yet, still working on a couple of questions, like timestamp accuracy and whether that's needed. Also wondering if we'd like to have a unique job ID, for example if jobs are running concurrently that makes it easier to find out which messages go with which build
* Some of our logging also is not really structured, just meant to be a line in the log, may need to parse some of that. 
* PR: https://github.com/dita-ot/dita-ot/pull/4581

Jarno also has PR to combine DITA 1.3 and DITA 2.0 chunking into a single module. The 1.x processing is much more complex, but could use 2.0 to handle the 1.x style chunks by rewriting tokens.
https://github.com/dita-ot/dita-ot/pull/4600

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

Not many updates this month

Few items on the board ....

* Docs issue [607](https://github.com/dita-ot/docs/issues/607) about the way we list message severities. May need to clarify whether the issue is how we phrase things, or if something else needs to change.
* "Edit this page" link didn't work for Stefan, Roger found that URL modification by Algolia (used if you land on a page by searching on our site) can throw things off; identifier is appended to the URL and that throws off the tool. Other issue - after switching to Netlify, Roger enabled the "pretty url" feature to make them ... prettier ... but can also throw off the web author integration. Issue 888 is filed. Jarno notes ... pages do have some metadata that tracks back to source, could possibly make use of that. Also, chunked / branch-filter topics may be problematic due to name changes.

## Item 4: Other discussion

Eliot has run into a subtle edge case that needs investigation. 
* If you specify copy-to on a topicref, AND you are using rewrite-filenames extension point, the resolved map reflects the re-written URLs in the href attribute, but not in the fully expanded copy-to attribute. Noticed because when using responsive webhelp for a preview, the rewrite option is needed to mimic actual doc site, and copy-to files didn't show up. 
* In preprocess, rewriting is reflected in job.xml file. At some point, hrefs get updated. Not clear where copy-to gets expanded, because likely at that point the update is needed.
* Jarno notes: part of copy-to processing is done early, part at the very end in transtype-specific code. Might not have covered this case when implementing rewrite logic. Ideal would be to create small test case and file an issue.
* Josh Johnson notes - he submitted a PR related to copy-to and rewritten names, that went into 4.3.1 ... should check if this is the fix https://github.com/dita-ot/dita-ot/pull/4569

Another issue - author added MD file using lwdita syntax
* Failed at runtime with Java error, looking for extension class from FlexMark namespace. Wondering if anyone might know what could cause that?
* Jarno has seen before. Usually Java's expecting an extension to be available, but it's not. Normally caused by bug in lwdita code. A small test case of the MD would be helpful.

Jarno and Roger were chatting about instructions for running OT with Docker; there are alternative Docker environments, like podman. Wonder if anyone is using our containers with those alternate tools? Will probably add as a note to documentation, that you can use these tools. 

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
