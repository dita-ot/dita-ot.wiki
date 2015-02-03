Attendance: Radu, Jarno, Robert, Roger

**Item 1: Any updates about prior releases?**

Any concerns about 1.x, 2.0?

Robert unable to build fixpack 2.0.1, due to failures during doc build (jar and jar-plugins built fine). Jarno thinks Roger had similar errors. Jarno suggest maybe: when you run build, it runs integrator, that messes with JAR file. If you remove integrator path from one spot in build, it may work. Roger uncertain, it was a month ago. Roger remembers issues with CLASSPATH.

Assuming 2.0.1 is built properly, we will post to github. Radu asks about SourceForge downloads - at this point it is really an archive for older releases.

Radu asks why we have to rely on Windows machines - it's because we ship a CHM version of the docs in the 
Windows package. Popular if outdated format for help on Windows.

Jarno has a Windows machine that is very rarely turned on - may try it out and see if it reproduces the issues.

Jarno questions about 1.8: have a few requests for fixes, for items fixed in 2.0. Don't really want to close the issues, but Jarno not interested in fixing that older release. How do we feel about handling them? For feature requests they want in 1.8: we may likely do it in 2.0 but it's not what they asked for. We do have a tag "obsolete" that is used for things fixed in newer version. But, that sounds sort of off-putting to some people. Maybe a tag like "FixedInNewRelease"?

**Item 2: DITA-OT 2.1 status and updates**



DITA 1.3: still pushing forward at OASIS. Trying to finish subject scheme section this week. Branch filtering coming soon. Conditional processing was last week.

**Item 3: Doc updates and plans**

If not covered above...

**Item 4: Other topics**