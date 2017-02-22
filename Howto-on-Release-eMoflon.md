This page outlines the steps for releasing eMoflon.

## Release Guidelines for eMoflon

The following subsections describe the minimal steps that are required for building an eMoflon release.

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
* **Create update site:** We use the standard Eclipse way to build the update site
 * Navigate to *site.xml*, right-click, *Plug-In Tools/Build Site*
 * The ant script *AntUtilitiesBuild.xml* contains target for (i) creating a ready-to-use archive containing all necessary files (e.g., *changelog.txt*), and (ii) cleaning all generated artefacts (to start over).
 * See *org.moflon.deployment.signing/README.md* for details.
* **Signing:** Sign the created update site
 * You will need the confidential eMoflon keystore (located on the network share at *.../Projects/eMoflon/signing*)
 * See *org.moflon.deployment.signing/README.md* for details.
* **Install new eMoflon in Test Eclipse:** Take another (ideally fresh) Eclipse and install the just-signed eMoflon.
* **Install eMoflon EA add-in** (only if changed!)
* **Run tests:** Use the Test Eclipse to execute all test workspace
 * A sample script can be found in the developer workspace: */org.moflon.doc.workspace.configuration/autoTestRunner/eMoflonTestRunner.sample.ps1*. Note that you have to adjust the branch of the developer workspace to checkout. The branch name is appended via '@' to the name of the workspace.
 * See also: [All tests green](Howto-on-eMoflon-Testsuites)
 * Test bootstrapping: Try to deploy eMoflon from the developer workspace that was created during 
* **Update handbook:** 
 * You may either re-use the current handbook (*https://github.com/eMoflon/eMoflon.github.io/tree/master/eclipse-plugin/beta/handbook*)...
 * ... or you may re-build the handbook by fetching *https://github.com/eMoflon/emoflon-docu/tree/master/Handbook* and compiling the LaTeX file *https://github.com/eMoflon/emoflon-docu/blob/master/Handbook/org.moflon.doc.handbook/src/eMoflonHandbook_mainFile.tex*
* **Publish update site:**
 * Checkout the repository *https://github.com/eMoflon/eMoflon.github.io*
 * Create a new subfolder *emoflon_x.y.z* in *https://github.com/eMoflon/eMoflon.github.io/tree/master/eclipse-plugin*
 * Replace the contents of folder *eclipse_plugin/beta* with the contents of *emoflon_x.y.z*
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


## **OUTDATED!** Preparing a Local Release

1. Switch to the eMoflon target definition (*Workspace -> Preferences -> Plug-in Development/Target Platform -> Tick moflon*)
1. Make sure your workspace is error-free
1. Open the **eMoflon menu**
1. Select **Deploy eMoflon...**
1. Choose an **appropriate target directory** and press **OK**
1. Wait until the background process terminates. Watch the eMoflon Console for error messages.

## **OUTDATED!** Preparing a Public Beta/Stable Release Update site
1. Update version numbers in
 * Eclipse projects (Version numbers have three segments, e.g, 2.10.0)
    * *org.moflon.ide.feature/feature.xml*, 
    * *org.moflon.deployment.updatesite/site.xml*
    * ANY feature that has a 'license feature' dependency to the core feature (e.g., org.moflon.ide.metamodelevolution.feature.
       * Update attribute *license-feature-version*
 * EA addin (Version numbers have four segments, e.g, 2.10.0.0)
    * *EAEcoreAddin.About.cs::AssemblyVersion*
    * *[EAEcoreAddin|EAEcoreAddinUnitTests|eMoflonCommandLine].AssemblyInfo.cs::AssemblyVersion* and *::AssemblyFileVersion*
1. Create a local update site (see above)
1. Perform all necessary steps to meet the release guidelines
1. Prepare the update-site for uploading
 * Structure: emoflon_[VERSION_NUMBER] (VERSION_NUMBER = X.Y.Z, see [Versioning Guidelines](https://github.com/eMoflon/emoflon/wiki/Versioning-Guidelines-eMoflon))
    * handbook/eMoflonHandbook_[VERSION_NUMBER].pdf
    * update-site2
    * version.txt (contains the string emoflon_[VERSION_NUMBER])
1. Sign the ready-to-upload version 
 * ...using the script *P/org.moflon.deployment.signing/eMoflon-Deployment_signer.bat*
 * The required keystore file is available in \\FS1\intern\...\eMoflon\signing.
1. Add the new version of eMoflon to https://github.com/eMoflon/eMoflon.github.io -> eclipse-plugin
 * Always create a folder named emoflon_[VERSION_NUMBER]
 * Additionally, copy this folder and set its name to **beta** or **release** (depending on the release type).
1. Create a new release at GitHub (https://github.com/eMoflon/emoflon-tool/releases/)
 * Re-use the structure of the previous releases
 * BUT be aware of the different handbook name.
1. Update your production Eclipse instance with the uploaded beta. Maybe you need to clear the Eclipse cache before.