This page outlines the steps for releasing eMoflon.

* **Setup:** Ensure that you have the current version of eMoflon installed
* **Dev workspace:** Ensure that you have a complete (*Modules All*), error-free developer workspace
  * Is autobuild enabled (Project -> Build automatically)? Otherwise, your code might not compile
  * Have all EAP files been exported since their last change?
  * If you encounter any errors after autobuilding, simply try to select all those projects and manually rebuild them.
* **Update target definition:**
  * This ensures that you have the latest bugfixes/updates of Democles
  * *Windows -> Preferences -> Plug-In Development/Target Platform*; Tick *moflon*; *Edit*; *Update*
* **Update changelog:** 
  * Note down the date of this release in the file *org.moflon.deployment.updatesite/changelog.txt*
  * You can find out what has changed since the last release, by going to https://github.com/eMoflon/emoflon-tool/issues and searching for *closed:>DATE_OF_LAST_RELEASE* (e.g., closed:>2016-12-29 for eMoflon 2.25.0)
* **Update Version Numbers:** Make sure to update all version numbers in all *feature.xml* files and in *site.xml*
  * There should *not* be a release with the new version number here: https://github.com/eMoflon/emoflon-tool/releases/
* **Create update site:** We use the standard Eclipse way to build the update site from the project *org.moflon.deployment.updatesite*
  * *Note:* The ant script *AntUtilitiesBuild.xml* contains target for 
    1. creating a ready-to-use archive containing all necessary files (e.g., *changelog.txt*), and 
    2. cleaning all generated artefacts (to start over).
  * (If you want to start over, open the *Outline* of *AntUtilitiesBuild.xml* and execute task *clean*)
  * Navigate to *site.xml*, right-click, *Plug-In Tools/Build Site*
  * See *org.moflon.deployment.updatesite/README.md* for details.
* **Signing:** Sign the created update site
  * You will need the confidential eMoflon keystore (located on the network share at *.../Projects/eMoflon/signing*)
  * See *org.moflon.deployment.signing/README.md* for details.
* **Package update site:** Prepare a .zip file containing the update site
  * Open to *org.moflon.deployment.updatesite/AntUtilitiesBuild.xml*
  * Execute target *createArchive*
  * The resulting .zip file is located in *org.moflon.deployment.updatesite/build*
* **Install new eMoflon in Test Eclipse:** Take another (ideally fresh) Eclipse and install the just-signed eMoflon.
* **Install eMoflon EA add-in** (only if changed!)
* **Run tests:** Use the Test Eclipse to execute all test workspace
  * A sample script can be found in the developer workspace: */org.moflon.doc.workspace.configuration/autoTestRunner/eMoflonTestRunner.sample.ps1*. Note that you have to adjust the branch of the developer workspace to checkout. The branch name is appended via '@' to the name of the workspace.
  * See also: [All tests green](Howto-on-eMoflon-Testsuites)
  * Test bootstrapping: Try to deploy eMoflon from the developer workspace that was created while running the tests
* **Update handbook:** 
  * You may either re-use the current handbook (*https://github.com/eMoflon/eMoflon.github.io/tree/master/eclipse-plugin/beta/handbook*)...
  * ... or you may re-build the handbook by fetching *https://github.com/eMoflon/emoflon-docu/tree/master/Handbook* and compiling the LaTeX file *https://github.com/eMoflon/emoflon-docu/blob/master/Handbook/org.moflon.doc.handbook/src/eMoflonHandbook_mainFile.tex*
* **Publish update site:**
  * Checkout the repository *https://github.com/eMoflon/eMoflon.github.io*
  * Create a new subfolder *emoflon_x.y.z* in *https://github.com/eMoflon/eMoflon.github.io/tree/master/eclipse-plugin*
  * Replace the contents of folder *eclipse_plugin/beta* with the contents of *emoflon_x.y.z*
* **Merge into master:**
  * Merge your development/test branch into the master branch.
* **Tag the release:** 
  * Create tag via https://github.com/eMoflon/emoflon-tool/releases/
    * Tag name: emoflon_x.y.z
    * Release name: eMoflon x.y.z
    * Use the text of the previous release as template and update all URLs carefully
  * In the same way, create a tag of the handbook via https://github.com/eMoflon/emoflon-docu/releases
* **Post to Google group:**
  * Announce the new release on our Google group: https://groups.google.com/forum/#!forum/emoflon
* **Update version number on Eclipse Marketplace:**
  * Visit https://marketplace.eclipse.org/content/emoflon/edit
  * Update the *Version Number*
  * Push *Save*