Attendance: Radu Coravu, Jarno Elovirta, John Pashley, Robert Anderson, Chris Papademetrious, Frank Wegmann, John Kirkilis

## Item 1: Any updates about prior releases?

3.7.3 should be prepped soon, Radu has submitted a lot of pull requests for various items Oxygen has found.

There's also a pull request against lwdita but not expecting to bump that plugin version in 3.7.3

Discussion of a new issue, chunking step loses namespaces - fix is likely more complicated than just turning on a switch to preserve it. Robert needs to open an item for tracking.

## Item 2: DITA-OT 4.0 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/29

* Merged an update for chunk=split, so that dita 2.0 token works now. Some corner cases may still be hit (like when there are duplicate file names, ids) but basic function is there. Spec has examples showing a topic ID becoming the file name, to help with those edge cases / conflicts the current implementation uses existing file name + ID. Keys are resolved before chunking, so uncertain if some items might not work as expected. Could, potentially, use the resource ID token that replaces copy-to with a file name.
* Several code cleanup items have also been merged


## Item 3: Doc updates and plans

If not covered above...

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day 2022

Live event now planned in Rotterdam, November 13th (Sunday). Need to start advertising, have a call for proposals.
https://www.oxygenxml.com/events/2022/dita-ot_day.html

## Item 5: Other topics

Question from Frank about content that is only located in Slack, is there any possibility of moving that to locations that are more findable? Yes - trying to push more of the general discussion items to here: https://github.com/orgs/dita-ot/discussions

Discussed a couple months ago and was already the goal, but more so now that Slack free accounts like DITA-OT will begin archiving all messages after 90 days.

Discussion of lwdita -- unfortunately little focus on this plugin right now, Jarno is the sole developer working on it / evaluating pull requests and his focus is more on DITA-OT 4.0 features. Difficult to get updates to lwdita without other developers involved.

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
