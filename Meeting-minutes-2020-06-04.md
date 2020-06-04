Attendance: George Bina, Jarno Elovirta, Robert Anderson, Lief Erickson, John Kirklis, Radu Coravu, John Pashley, Roger Sheen, Zoe Lawson, Frank Wegmann

**Item 1: Any updates about prior releases?**

3.5.1 expected out today. Project board for 3.5.1: https://github.com/orgs/dita-ot/projects/22

Another couple tickets in, some look a bit easy but don't want to hold up 3.5.1 so will expect those in 3.5.2.

**Item 2: DITA-OT 3.6 or 4.0 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Radu added some issues against markdown to DITA converter. If you have titles in Chinese, the IDs of the generated titles are missing. Another issue: if people do not follow header level conventions, converter breaks. Maybe should tolerate them? Should be strict if input is mdita, maybe could be more tolerant with markdown. Not sure if skipped heading leads to an empty DITA title, or if the heading should be bumped up a level; arguments for both sides... there is not really a Correct Answer for recovery, but should have recovery (not crashing).

Jarno tried to update to use new XML resolver; wasn't able to make work because Eliot has been using URNs in DITA, and the new resolver doesn't support URNs. Until that's supported, stick to old Apache resolver.

Also experimented with Saxon 10; some problems so currently on hold. 

Build scripts throw errors with latest version of Gradle. Decided to leave that way for 3.5 but at some point should look at that. Impacts docs build that rely on Eero's gradle plugin (also throws errors with latest Gradle version). Not urgent but also don't want to wait until last minute, better to handle soon. Issue: new versions of Gradle treat some constructs from our builds as deprecated. If you run it, you get a warning that it will stop working. Not sure if they have yet released the version that turns off support.

Consider deprecating `eclipsehelp` plugin -- just meaning that it does not ship with DITA-OT? It has already been moved to a new repository. It has not been updated in a long while so it's also possible "state of the art Eclipse Help" has moved on? Nobody on call familiar enough right now to know. Frank using Eclipse Help but likewise old bundles and not coming from DITA.

Discussion of plugins: if toolkit is installed on Windows in Program Files, some systems may simply disable the ability to install new plugins or run the integrator. Jarno has played around with plugins that install in an App directory but had issues; may peek at that for fun.



**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day**

On pandemic hold

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/
