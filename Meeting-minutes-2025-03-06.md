Attendance: Robert Anderson, John Pashley, Lief Erickson, Radu Coravu, Jarno Elovirta, Justyna Hietala, Jason Coleman, Josh Johnson, Brianna Stevens-Russell, Sean Hocum, John Kirkilis, Chris Papademetrious, Amit Siddhartha, Eric Sirois,

## Item 0: Change to regular meeting date?

OK to switch to fourth Thursday of the month, rather than first? Will plan on that - next meeting is April 24th

## Item 1: Any updates about prior releases?

Branch created for 4.3.1

Have a security fix in progress, and hoping to include a chunking fix for DITA 2.0

New issue about CLI using wrong output directory if you don't specify one, seems to be a regression, should try and fix that

Eric Sirois looking to open a pull request for URL in `<reltable>` issue. Has a fix for 3.7.4, so will create a PR for a `support`; would also like a fix for 4.3.1.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

From Justyna's poll about wish-list items -- one was, when you have a project you can only run _all_ the deliverables, or just one. So creating a `--deliverable` param something you can specify more than once; run as many as you want with one command.

Thinking about adding a security manager, based on Radu's discussion in Copenhagen. Problem is, it has to be added _everywhere_ that OT accesses files, which is difficult. Also, plugins could skip it and do what they want. So really would need single point of entry for reading/writing. Plugins written with Ant will always be able to access whatever they want, but those we write could use the security manager. So question is: just because someone can write a plugin to get around it, should we not proceed? Or should the system running OT be given the responsibility?

Added `--stacktrace` option to CLI. When you have a fatal error at end of build, it will print out stack trace. By default, that will not come out, because it's not useful for most users - only useful to those actually developing OT code.

Open PR about structured logging - JSON log format, one object per message. Can use with `--logger=json`. If feedback on the approach, please add to the pull request
https://github.com/dita-ot/dita-ot/pull/4581

Robert trying to support DITA 2.0 navtitle element, and also hardware domain. Jarno would like to look at `keytext` element in DITA 2.0.

Josh opened a PR about `copy-to` attribute not resolving on the home page; an issue noticed with map-first processing. Would like to get this merged. Looks like a good candidate for a patch, currently targets `develop` branch. Need to add a test case of some sort:
https://github.com/dita-ot/dita-ot/pull/4569

## Item 3: Doc updates and plans

Need to update docs to link to the Copenhagen conference details.

## Item 4: DITA-OT Day 2025

If an email goes out to participants, Jarno has suggestions on some additional info. In Justyna's session, people submitted wish-list items for things they would like in OT, and several of those are already present. For example, processing a topic with keys resolved, you can pass in a 'resources' option. Some of these things are defined in CLI syntax but don't have examples or details elsewhere, may have been missed.

Multiple instances of people asking for Incremental Publishing. We suspect what they want is ... faster builds, because incremental publishing sounds like a way to get there. But it's ... very challenging.

If we have a conference next year, one good idea would be -- "here are all the features you might have missed"

Amit suggests that it would be good to have a DITA focused conference in India; many of us would like to do that, but scheduling is difficult. Also worth noting that the regular participants at DITA-OT Day in Europe may not be required to have the same event in India.

## Item 5: Other discussion

Discussion of what characters are allowed in conditional attributes. Thoughts: a lot of folks use subject schemes to control values, in which case you'd have the same limitations on characters (has to be a valid key to be in the scheme). Conditional values also can be grouped with parenthesis so should not use those as part of a value.

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
