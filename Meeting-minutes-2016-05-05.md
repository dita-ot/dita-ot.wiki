Attendance: Robert Anderson, Kris Eberlein, Eric Sirois, Roger Sheen, George Bina, Jarno Elovirta, Bill Burns (Vasont), Bill Gamboa (Astoria), Bob Johnson, Leif Erickson, Eliot Kimber

**Item 1: Any updates about prior releases?**

Expect 2.2.5 in the next few days; Robert has been adding fixes, Shane and Eliot each added pull requests. Robert's trying to evaluate a lot of old backlog items to see what can be cleared out / closed [see backlog topic below]. Plan to release on Monday.

**Item 2: DITA-OT 2.3 status and updates**

Next major release. Robert will be working on more PDF language support. At least get in strings and character set files for all remaining languages to bring up to parity with XHTML. Indexing may be problematic for Korean, Traditional Chinese, but still hoping to get that in.

Robert also commits: go through every open issue before 2.3 comes out. Process over last 2 weeks has been mostly scanning for issues (based on title or tag) that should be easy to handle. Need to actually open / consider every open issue. Will likely result in more backlog items for discussion at these calls.

**Item 3: Doc updates and plans, update on documentation call**

For 2.2.5, Roger adding some easy fixes that had already gone into the develop branch. Plan to have release notes updated by end of week.

For 2.3 docs, working on information about customizing PDF. Hasn't been much in docs in past. Kris started adding some info, Roger took those in and added more. Latest in Roger's fork here, would like review. Particularly of best practices that might be covered here - opinions differ out in the world. Will be much follow-up at doc call next hour. Dev docs:
http://infotexture.github.io/dita-ot.github.io/dev/dev_ref/pdf-customization.html

**Item 4: DITA-OT Day 2016**

November 13 in Munich. Not much to update since last call.

**Item 5: Other topics**

...?

**Item 6: Backlog discussion**

Robert has been taking a deep dive into the backlog, trying to close out obsolete / invalid defects and fix the low hanging fruit. The backlog is still large, with 100+ open feature/enhancement requests. Many remain open because the core development team finds them interesting but does not have time or interest to do them. The large backlog is a problem: our small team cannot regularly update that many items, submitters may feel like the feature is coming when it is not, or they may simply feel ignored. It's also easy for things we do want to work on to get lost among the noise.

Jarno and Robert considered coming up with a tag that conveys "This might be a nice feature, but we do not expect to have time for it". Instead, planning to use the existing tag "inactive", and close the issue with a comment like: "Closing this as inactive - nobody on the development team is currently expecting to implement. It can be reopened if an interested party wishes to work on it." Before closing, Robert wants to go through some at contributor calls, just to verify that other developers on the team agree with the status. 

Roger: some other projects use a system that automatically closes issues after a specified time period. Maybe automatically tag the issue with "inactive" after X months without activity; automatically close if it remains open after X+Y months.

Eliot: probably an appropriate way to deal with some of the backlog.

Will keep this item up for discussion at next call, seems general agreement on this idea but no discussion of what the time period would be.

Robert has been going through backlog but has been most based on random opening, as well as deeper dive based on tags ("bug", "feature", "enhancement"). Expecting to do at least a quick read of every open issue before 2.3 comes out end of May.

Roger: for incoming issues, may want to consider a template. Can even include a checkoff list, for sample files, log, etc. Robert really likes this idea.

General discussion of how to handle new issues that are more questions / discussion items than actual requests for changes. There will always be issues coming in that might be better for other venues. Robert's general (unstated) policy to this point - first one or two from any user, tend to answer and close, if more come in from same user, try to point to better forums like [dita-ot-developer](https://groups.google.com/forum/#!forum/dita-ot-dev) list.

A list of candidates for closing as inactive:
* Figure/table numbering mismatch in topicpull vs dita2html #1131 https://github.com/dita-ot/dita-ot/issues/1131
 * Robert's summary: request to create a common set of numbering code for use by both `topicpull` and `dita2html`, to avoid any future inconsistency
* PDF2: Add region-start and region-end in layout-masters.xsl. #1184 https://github.com/dita-ot/dita-ot/issues/1184
 * Robert's summary: suggestion that this would be useful
* Index generation should be independent of transtype. #1187 https://github.com/dita-ot/dita-ot/issues/1187
 * Robert's summary: merge two existing index processes (HTML based and PDF based). Good idea but HTML based currently has little to no activity, don't see much work happening with it so probably little benefit.
* Incorrect link resolution with duplicate topics in PDF #1337 https://github.com/dita-ot/dita-ot/issues/1337
 * Robert's summary: suggest a new algorithm + new parameter to determine how to resolve links to `file.dita` when `file.dita` appears multiple times in one PDF.
* "Official" DITA-OT Plugin for Maven #1259 https://github.com/dita-ot/dita-ot/issues/1259
 * Robert's summary: extreme activity on this in late 2013, but lost steam and both sides (the target Maven repository, our build process at github) have moved on significantly.
* Add parameters for custom CSS for frameset file #1264 https://github.com/dita-ot/dita-ot/issues/1264
 * Robert's summary: old request that is probably not as useful now; desired result likely achievable in custom plugins.
* dita2odt: colwidth values are not taked in account in tables #1410 https://github.com/dita-ot/dita-ot/issues/1410
 * Nobody is working on the current version of ODT. Jarno has made a start at a complete refactoring but it's incomplete. Don't expect anybody to take this up.

Discussed each item above, agreed to mark as closed / inactive.

Did not have time to discuss the following backlog items, will be on agenda for next call:
 * 1.3: Report uses of @print attributes #1776 https://github.com/dita-ot/dita-ot/issues/1776
 * Two related indexing issues, [Index page should contain link to page also for parent indexterm #2126](https://github.com/dita-ot/dita-ot/issues/2126) and [Formatting of child indexterms #1903](https://github.com/dita-ot/dita-ot/issues/1903)
 * Use DITA to manage string content and vars? #2310 https://github.com/dita-ot/dita-ot/issues/2310
 