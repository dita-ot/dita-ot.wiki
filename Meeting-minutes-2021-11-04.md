Attendance: Robert Anderson, Radu Coravu, John Pashley, Mitch Abrams, John Kirkilis, Chris Papademetrious, Jarno Elovirta, Frank Wegmann, Lief Erickson, Roger Sheen, Bill Burns

## Item 1: Any updates about prior releases?

Any patches planned or other concerns about 3.6? 

<!-- Project board for 3.6.1: https://github.com/orgs/dita-ot/projects/28 -->

## Item 2: DITA-OT 3.7 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/27

Still thinking release mid-December

Since last meeting, have cleared up dependencies on Travis-CI so no longer using that. Have also been improving CI process for docs, now has Github Action for building pull requests.

Still need a review on the PR for mapref/peer, would like to have a test case on it to ensure it's valid (PR has test case attached but would like one integrated): https://github.com/dita-ot/dita-ot/pull/3790

Working on inconsistencies with variable strings - would like to consolidate on one format (the original `str` vs the one that came from Idiom with `variable`, then Jarno added a slight tweak in 2014 to have a transtype-independent one). 

## Item 3: Doc updates and plans

* gen-user-scripts and related: have done a lot of discussion about them, whether to deprecate. Plan: should mark them as deprecated, in a new pull request. Can finally merge the long-open PR for moving CSS calls around.
* Discussion around whether to ship Jarno's PDF customization code. Would like to, need help/feedback with some aspects of it. Will plan to work on that, writing the docs / testing the code will go hand in hand.

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: OASIS DITA

Extended discussions of lwdita status ... with Carlos stepping back a lot of things are up in the air. Regardless, likely need to update the grammar file versions that are shipped today.

One very minor grammar file change coming to DITA 2.0 grammar files (new element, with new attribute, making that attribute required) -- will push into DITA-OT once it's available in OASIS repo.

## Item 5: Other topics

...

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
