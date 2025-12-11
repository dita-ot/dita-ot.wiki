Attendance: Robert Anderson, Radu Coravu, John Pashley, Radu Coravu, Jarno Elovirta, Josh Johnson, Jason Coleman, Roger Sheen, Eric Sirois, Julien Lacour, Amit Siddhartha, Suchitra S

## Item 1: Any updates about prior releases?

No updates this month

## Item 2: Doc updates and plans

- Refactor docs build for Gradle 9 compatibility
  https://github.com/dita-ot/docs/pull/644
- Testing Jeremy Jeanne’s new Gradle plug-in
  https://github.com/dita-ot/docs/pull/645
- Documenting deprecated parameters like outputFile.base
  https://github.com/dita-ot/docs/issues/648

For first two, would like to merge after Jarno's review. Likely no impact to other DITA-OT developers / customers, but wanted to make sure the change is noted in case anyone else is using the plugin.

For the third item, had this issue filed, Stefan pointed out that the `outputFile.base` parameter is deprecated in the code, but isn't marked that way in the docs. Considering ways that we could mark the parameter as deprecated in the code, and add updates to our doc generation to pass that along, such as adding a static statement or an outputclass. Or, could just add it manually after generating, because there are not many of them. Would prefer to have it automated.

## Item 3: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

What is our theme / scope for this release? What do we want to highlight in the release notes? Have a lot of maintenance updates. Robert has some DITA 2.0 stuff that would be good (covered below). Jason also notes some conference related dev that should happen, which is discussed in https://github.com/orgs/dita-ot/discussions/4721 - unsure of timing for fixes.

* Preferred approach for handling link text from DITA 2.0, and compatibility with 1.x -- is it OK for the intermediate map (after mappull) to include both sets of elements? `<linktext>` (DITA 1.x) and `<linktitle>` (DITA 2.x) can both exist, neither exists in the other version. `<navtitle>` exists in both, but with different class attributes, and DITA 2.0 adds `title-role="navigation"`. We could have both linktext and linktitle in the processed map; for navtitle, we could have one element with both classes, or two separate elements with same name / valid classes. Two navtitles with different classes will be fine for any processor that works off of `@class`, could cause problems for custom extensions that match on the element name.
* We already do the "both attributes" approach for compatibility with domains/specializations attributes. This is easy to do with linktext/linktitle. For navtitle, for maximum flexibility with existing code / extensions, probably want to try with the class att merging, least possibility of breaking extensions and 1.x users.
* This also impacts the normalization plugin. Interesting idea for that, adding a toggle that would say "output 1.3" vs "output 2.0" vs "output normalized version of what I put in".
* Would be nice to get the "deprecation" and "Replaced by" notations in for our next release, as discussed with docs above; would be a good feature and make our docs better.

## Item 4: DITA-OT Day 2026 Brussels

Agenda is set: https://www.oxygenxml.com/events/2026/dita-ot_day.html

Currently 43 people registered, 10 speakers. Still can fit in new proposals if they come, can remove some of the free time, and Robert is happy to give up some time from his several spots.

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Next meeting planned for Jan 22, just a bit over a week ahead of DITA-OT Day.