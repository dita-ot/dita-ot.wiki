Attendance: Robert Anderson, Radu Coravu, Julien Lacour, Kristen Eberlein, Bob Johnson, Frank Wegmann, Lief Erickson, John Pashley, Chris Papademetrious, Jarno Elovirta, Roger Sheen, Bill Gamboa, John Kirkilis

## Item 1: Any updates about prior releases?

Patches planned or other concerns about 3.7? Project board for 3.7.1: https://github.com/orgs/dita-ot/projects/30

Will probably be more aggressive about patching 3.7 with the expected next release being a big bump to major release 4.0.

Discussion about next release of FOP - usually that would only go in a minor release like 3.8. May not come up because looks like new FOP does not have a lot of updates.

Radu added issue about Saxon 11, but that should go to 4.0.

<!-- Project board for 3.7.1: https://github.com/orgs/dita-ot/projects/30 -->

## Item 2: DITA-OT 4.0 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/29

* Should move to Saxon 11 sooner rather than later
* Should we also update Java sooner? Not as important, we already use newer Java in Docker and Java is aggressively backwards compatible, so don't need to push to new version quickly for testing purposes. 3.7 patching will remain on older version. We are technically still on Java 8 but probably better for people to use a newer version. Radu notes that Java 17 on Windows seems to add processing time by about 25%. 
* PR started for the skip properties discussed last week, replacing them with build.step-name, with true/false flags that default to true. Still needs some work for PDF, which disables some steps. https://github.com/dita-ot/dita-ot/pull/3851
* Started adding XSpec tests for table border processing. Got pull request from AH for this, and the code for this has always been too complex, so really wanted a test first to see what the change does.
* Have not been touching the PDF Template code yet, which is stored in another repo
* Jarno has not been looking at DITA 2.0 coverage yet; at some point need to look at `chunk="split"`
* Robert started working on nested steps, and it grew more complicated than expected - should be straightforward but a lot of legacy code that is messy
* Raises question of whether modules should support both 1.x and 2.0 in same rendering XSL. For now, yes, unless / until we hit a blocking issue. Keeps development much simpler, and worry about confusion where a map with 1.x and 2.x topics would be running a mix of virtually identical (but not the same) rendering XSL.
* Probably want a statement about mixing versions in 2.0. Paraphrasing: "will probably work to mix versions, but there may be cases were it breaks, and you should make the versions consistent. Probably more important than in maps (all 2.x maps or all 1.x maps is likely to get more consistent / expected processing).

## Item 3: Doc updates and plans

Not a lot of updates since 3.7 released. Have a pull request from Stefan, suggests an update around adding strings files - sharing custom string files between languages. (Usually have one file per language, he has a case where some strings are customized but used across all languages.) So update shows how to (for example) have Icelandic pull from both some common added strings and from some Icelandic items.

Lief has been tracking down an old docs build error on Windows related to coderef to a CSS. Traced to typographic quote characters that we use for abbreviations / acronyms in glossary -- we use CSS before/after pseudo-classes -- those characters failed. Could be related to different default character set on Windows. Could update in DITA-OT 4.0 so that we enforce a default of UTF-8, have to specify if want something different.

Another doc issue, had navtitle errors when using `chunk="to-content"` -- need to follow up.

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Gathering

Still in the future...

## Item 5: Other topics

Discussion of closed RNG issue, has not been fixed: https://github.com/dita-ot/dita-ot/issues/3253

Discussion of missing file not failing strict mode: https://github.com/dita-ot/dita-ot/issues/3858 -- probably not expected behavior. It was not implemented in a really exhaustive way (testing every type of error to ensure it fails), but this one sounds like a bug. Could try to fix in 3.7.1.

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
