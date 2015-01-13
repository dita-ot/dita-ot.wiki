Attendance: Robert, Roger, Jarno, George, Eliot, Shane

**Item 1: 1.8.x release status**

No current plans. Have a few items in the branch that are rather old. Could release if needed; others can build as needed.

**DITA-OT 2.0 status and updates**

2.0.1 patch release tagged. Packages not built yet (Jarno's missing a Windows machine). Need to clone master. If you have existing master, you have doc in main repo. But for 2.0.1 it's in sub-repo. May cause some issues. If you get issues switching branches, do a fresh clone. 

No branch yet for 2.0.2. 

**DITA-OT 2.1 development**

OASIS really pushing towards final spec in March - should have "final" language then, at least as reviewed by TC itself before public review.

Robert opened new issue about removing keyref processing from final XHTML code, adding `@dita-ot:href` to non-linking elements like phrases that get links from keyref. Should not be too complex. Jarno may grab this issue but if somebody gets there first. Changes should be in the Java code for keyref resolution. Haven't thought about keyword part - resolving text - may not want to do it for empty elements like abbreviated-form? Haven't fully thought out, if later rendition step expects empty element. 

Side effect: could have a doc topic about "output of preprocess". Document the changes made, but more specifically the PIs and namespaced attributes/elements. Should at least open an issue with stuff we already know about.

Other 2.1 issue: Jarno has been working on Markdown parser integration, to use it as DITA input file (looking ahead to lightweight DITA / markdown integration). Reads in markdown, converts to DITA, remainder of processing goes as usual. Don't want it in core OT - doing it as plugin. While working on this, noticed that the way we let plugins integrate Java JAR code is rather broken. It's used by PDF2 - we give Ant a list of JAR files - when new tasks are created, you can use that list. Problem: Ant uses multiple class loaders, not always easy to get access to them, making this sort of a broken system. Docs currently say: configure your plugin like this to find the jar, but it doesn't really work in all situations. We currently have the "dita" command and the traditional batch calling-of-ant approach. OK with forcing those using the traditional approach to keep working as-is but "dita" command line should Just Work. Could fork ant launcher, but don't really want to do that. Could have dita.bat shell file become a template file - rewrite to insert list of JAR files from plugins. All other templates are XML so this would be new. Also considering - setting local environment variable that is used as local classpath. Haven't come up with any more elegant solutions.

Oxygen's way of running DITA-OT is sort of a third way. Launches new instance of JVM, call Ant there. Set JAR files using the -lib argument. Would be convenient if Oxygen could read the list of plugin JARs from somewhere. Also not sure how to handle that.

Eliot's comment: thinking having separate script file is probably the best approach. 

Jarno: want to make sure we don't leave Oxygen behind (or something working in the same manner). Could generate the environment variable script but also generate an XML file that is easily readable by Oxygen or a CMS or whatever.

Other question: have a plugin that generates Microsoft Word XML output - output is similar to ODT, but no shared code. One requirement - everything split between blocks/inline elements. Blocks can't nest blocks, except for tables. Have a first step that breaks everything into blocks/inline - is that general enough to be part of OT as a useful building block? Eliot and Robert both think yes. It's also similar to the troff approach, which starts by converting DITA to a set of block/inline elements. 

**Doc updates and plans**

If not covered above...

**Other topics**