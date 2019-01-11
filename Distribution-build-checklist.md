Step by step instructions for releasing OT distribution package.

**_OBSOLETE_**

## Version number increment

DITA-OT has the version number in three different locations:

* build.properties
* src/main/lib/configuration.properties
* src/main/doc/keyrefs.ditamap

These should be updated for each release, except for maintenance releases where the documentation should still reference the main release number.

## Build milestone distribution packages

*DO NOT USE THESE YET, NOT FINISHED*

In examples, release is 1.5.3, commit d3877c148436a5d651b81917fd117c61f6c7c06d.

<ol>
<li>Get latest code from GitHub <pre>git fetch origin</pre></li>
<li>Create local branch for old release <pre>git checkout -b B_MT1-5-3 origin/B_MT1-5-3</pre></li>
<!-- JE: Why should we push here? -->
<!--li>Push to GitHub <pre>git push origin</pre></li-->
<li>Get list of commits <pre>git log --pretty=oneline <previous-release>..HEAD</pre>Check that release notes list all issues.
<li>Tag release commit and push to GitHub <pre>git tag -a T_B_MT1-5-3-M4 d3877c148436a5d651b81917fd117c61f6c7c06d</pre>
<li>Push tags to GitHub <pre>git push --tags origin</pre></li>
</ol>

## Moving from one version to next

Moving from release 1.5.4 to release 1.6 developement branch

<ol>
<li>Get the latest code from GitHub <pre>git fetch origin</pre></li>
<li>Create local branch for old release <pre>git checkout -b B_MT1-5-4 origin/B_MT1-5-4</pre></li>
<li>Switch to master <pre>git branch master</pre></li>
<li>Merge release branch to master <pre>git merge --no-ff B_MT1-5-4</pre></li>
<li>Push to new branch to GitHub <pre>git push origin master:refs/heads/B_MT1-6</pre></li>
</ol>

## Upload distribution packages

1. Build the latest documentation: `ant dist`
2. Connect with sftp to `stfp://frs.sourceforge.net`, directory `/home/pfs/project/d/di/dita-ot`
3. Upload distribution packages

## Update SourceForge.net website

1.  Add a news item to [Project News for DITA Open Toolkit](https://sourceforge.net/news/?group_id=132728) for the new release.
2.  Rebuild documentation for SourceForge website and upload
    2.1. Build the latest documentation: `ant -f buildSourceForge.xml`
    2.2. Connect with sftp to `stfp://frs.sourceforge.net`, directory `/home/project-web/d/di/dita-ot/htdocs`
    2.3. Copy the existing documentation to release-specific directory
    2.4. Upload the new documentation

## Announce

1.  Email to dita-users and dita-ot-developer
2.  Update dita.xml.org wiki:
    2.1. Update official release page - for example, http://dita.xml.org/node/3101
    2.2. Update main page with latest release information: http://dita.xml.org/wiki/the-dita-open-toolkit
    2.3. Create a landing page for the next release