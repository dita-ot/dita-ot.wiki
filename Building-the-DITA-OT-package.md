# Building the DITA-OT package for release or local use

_**OBSOLETE: Update to use Gradle etc.**_

See readme for the code base: https://github.com/dita-ot/dita-ot

This task describes how to build the DITA-OT package (minimal, standard, and full package) using the source located in github along with any local changes. These instructions are a simple way to build the package with Git Bash, which is commonly used with Git; instructions may differ if you are not using Git Bash, or if you already have Ant and other libraries set up.

1. Ensure that you have the latest code from github. Any local changes you have made to the source will be reflected in the package.
1. (Optional) Update `doc/keydefs.ditamap` to define the current version (set the key "release.version"). This will be the release reflected in the generated documentation.
1. (Optional) Update `src/main/lib/configuration.properties` to define the current version (set the property "otversion"). This will be the version reported by the code, and will be reflected in the generated package names.
1. (Optional) To get extra support explicitly designed for the XEP processor in your PDF output, copy `xep.jar` into `src/main/plugins/org.dita.pdf2/lib/xep/lib/`
1. Copy the Ant directory into `src/main/tools/ant/` -- if you are not trying to upgrade Ant, this can be done by copying the `tools/ant/` folder from the previous milestone or release into your clone.
1. (Optional) Ant is required to build the packages. If you do not have Ant set up, change directories into `src/main/` within Git Bash, and run `startcmd.sh`
1. Back in the main directory, run: `ant -f build.xml jar` to build dost.jar. This must be built **before** the package is created, because dost.jar itself is used to build documentation while generating the packages.
1. Change directories into src/main/ within Git Bash, and run `ant -f integrator.xml` to ensure plug-ins are properly integrated for the build.
1. Back in the main directory, run: `ant -f build.xml`

The packages will be generated in the `target\` directory.