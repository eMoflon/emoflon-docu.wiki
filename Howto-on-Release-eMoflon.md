This page describes how to deploy eMoflon locally and how to prepare a new update-site of eMoflon (from a technical viewpoint).

## Release Guidelines for eMoflon

The following subsections describe the minimal steps that are required for building a public beta or stable release.

### Beta release
* Install current (or appropriate) version of eMoflon
* Create a fresh/empty workspace
* Checkout eMoflon (all modules, incl. MOSL)
* Update target definition:
 * *Windows -> Preferences -> Plug-In Development/Target Platform*; Tick *moflon*; *Edit*; *Update*
* Eclipse plugin
 * [All tests green](Howto-on-eMoflon-Testsuites)
 * Test bootstrapping:
  * Deploy from autotest Developer Workspace
* EA addin (only if changed)
 * Build addin in Visual Studio
 * Install (fresh/upgrade)
 * Open Ecore / SDM / TGG diagrams
* Create tag via https://github.com/eMoflon/emoflon-tool/releases/
 * Tag name: emoflon_x.y.z
 * Name: eMoflon x.y.z

### Stable release
All conditions for *Beta* apply - additionally:
* Handbook
  * Spellchecking
  * High-level sanity check (scroll through all parts)
  * Checkout all solution projects and make sure that they build
* Eclipse plugin
  * Code Review
    * Check for critical warnings (deprecation etc.) and get rid of easy-to-solve warnings (as good as possible)
    * Check Manifest.MF files: (i) no import package declarations, (ii) no explicit version numbers to eMoflon dependencies
  * Execute the tests for *Eclipse Mars* (in addition to *Eclipse Neon*)
    * This should reveal whether certain dependencies (esp. to EMF are set to too high values)
  * Test all menu entries
    * Visualization (SDM, TGG, Ecore)
    * Validation (with EA running and with EA closed)
    * Build / Build dirty only
    * Reconfigure logging
    * Install workspace
* EA addin
  * *General:* Open and inspect all dialogs and diagrams at least once
    * Object variable dialog (all tabs)
    * CSP dialog
    * TGG CSP dialog
    * eMoflon panel (all tabs, all buttons working?)
    * ...
  * Ecore
    * Incremental meta-model construction
    * Renaming of attributes etc.
  * SDM
    * esp. Object-variable dialog: nested attribute constraints
  * TGG
    * esp. Rule refinement


## Preparing a Local Release

1. Switch to the eMoflon target definition (*Workspace -> Preferences -> Plug-in Development/Target Platform -> Tick moflon*)
1. Make sure your workspace is error-free
1. Open the **eMoflon menu**
1. Select **Deploy eMoflon...**
1. Choose an **appropriate target directory** and press **OK**
1. Wait until the background process terminates. Watch the eMoflon Console for error messages.

## Preparing a Public Beta/Stable Release Update site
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