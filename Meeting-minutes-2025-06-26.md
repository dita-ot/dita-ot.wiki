Attendance: Radu Coravu, John Pashley, Robert Anderson, Josh Johnson, Chris Papademetrious, Jarno Elovirta, Amit Siddhartha, Jason Coleman

## Item 1: Any updates about prior releases?

Just had a patch go out with a single fix. 

A new contributor submitted a PR to the develop branch - but may want to rebase it and have it be a new patch item.

## Item 2: DITA-OT Next Development status and updates

Jarno has been busy with DITA 2.0 related work. 

Upcoming change waiting on TC signoff, to support renamed outputclass value within the ditaval

Worked on keytext element support, think it is merged already.

Jarno has been playing with dita-lang.org for better previewing / reviewing.

Discussion about possibility of going beyond the spec for ditaval...
* Could we support filtering based on outputclass? Feels wrong to Robert, because values don't work the same there as in the filter atts. If you have 3 values on platform - they all apply, "This element is relevant for these three platforms". So filter will only exclude if all three excluded. Outputclass, not quite the same; often style related, and you don't exclude based on style. If you have a value you want to exclude, you may also have style token that means it stays.
* Wonder about putting 2 values in the `val` attribute. So -- "Filter only if these two values are both specified". Interesting idea, no objections.
* Wonder about a greater/less than value? Like -- filter revision values greater than X, rather than listing them all. 

josh johnson -- submitted issue a couple weeks back about error messages appearing in the wrong spot:
https://github.com/dita-ot/dita-ot/issues/4642
* Chris P has also hit this issue. Have filed issues in the past. But could help explore it.
* Likely related to the processing order, with sax pipe reading everything before the full context is known. Could flip order of some things but that often causes regressions, because it changes some processing.
* Chris will take a look.

Another discussion item, about copy-to. Have talked a bit about this with Eliot, he hadn't considered the idea of files needing to move to a new path. Don't have a completely good answer on this now. Really need spec to clarify how this can be done.

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

* Fixed Stefan’s [#607](https://github.com/dita-ot/docs/issues/607) to clarify the message severity values
* Updated several outdated DITA spec links for 4.3.3

Jarno has moved the dita-lang.org implementation to Eleventy. May also happen for DITA-OT website, move from Jekyll to Eleventy, it's newer and may be easier to work with.

## Item 4: Other discussion

Think we will skip the July meeting; we usually miss start of August but meetings are now end of month so end of July makes sense. Next meeting will be end of August, 28th.