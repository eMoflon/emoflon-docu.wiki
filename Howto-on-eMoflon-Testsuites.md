## Purpose
This page describes how to use the eMoflon autotesting framework.

## Instructions
**Note:** 
 * Most of the tests are freely accessible via GitHub (see https://github.com/emoflon/emoflon-tests).
 * For running test workspace *transformationZoo1.psf*, you need additional privileges.

1. Deploy eMoflon to a local folder on your system.
1. (If necessary,) download a fresh Eclipse (with modeling tools) and install eMoflon from your local update site.
 * You need not restart Eclipse after the installation has terminated - just close it.
1. EGit tends to use a central place to store the checked out repositories (e.g., %HOME%/git)
 * This causes problems if you run multiple workspaces that access the same repository (e.g., emoflon-tests) -> concurrent access.
 * To avoid such situations, you may reconfigure Git to place the cloned repository in the workspace (*Window->Preferences->Team/Git: Default Repository Location=${workspace_loc}/git*)
1. Copy the following PowerShell script to a local directory: 
 * https://github.com/eMoflon/emoflon-tool/blob/master/org.moflon.doc.workspace.configuration/autoTestRunner/eMoflonTestRunner.sample.ps1
1. Customize the script by following the instructions in the script.
 * If you plan to use your PC while the tests are running, it may be a good idea to reduce the priority of the launched Eclipse instances via the appropriate configuration parameter.
1. Open a PowerShell and run the script. 
 * Please verify that the shown configuration matches your expectations (selected workspaces etc.)
 * In case of doubt, run the script with only few/small test workspaces (e.g., *Democles0*)