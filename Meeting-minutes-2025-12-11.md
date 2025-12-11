## Item 1: Any updates about prior releases?

...

## Item 2: Doc updates and plans

- Refactor docs build for Gradle 9 compatibility
  https://github.com/dita-ot/docs/pull/644
- Testing Jeremy Jeanne’s new Gradle plug-in
  https://github.com/dita-ot/docs/pull/645
- Documenting deprecated parameters like outputFile.base
  https://github.com/dita-ot/docs/issues/648

## Item 3: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

* Preferred approach for handling link text from DITA 2.0, and compatibility with 1.x -- is it OK for the intermediate map (after mappull) to include both sets of elements? `<linktext>` (DITA 1.x) and `<linktitle>` (DITA 2.x) can both exist, neither exists in the other version. `<navtitle>` exists in both, but with different class attributes, and DITA 2.0 adds `title-role="navigation"`. We could have both linktext and linktitle in the processed map; for navtitle, we could have one element with both classes, or two separate elements with same name / valid classes. Two navtitles with different classes will be fine for any processor that works off of `@class`, could cause problems for custom extensions that match on the element name.

## Item 4: DITA-OT Day 2026 Brussels

Agenda is set: https://www.oxygenxml.com/events/2026/dita-ot_day.html

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/