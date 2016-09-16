This page describes how to use the eMoflon autotesting framework.

**Note:** You need access to the eMoflon tests repository: 
 * URL: https://dev.kom.e-technik.tu-darmstadt.de/redmine/projects/es_emoflon-tests
 * For running test workspace *transformationZoo1.psf*, you need additional privileges.

1. Deploy eMoflon to a local folder on your system.
1. (If necessary,) download a fresh Eclipse (with modeling tools) and install eMoflon from your local update site.
 * You need not restart Eclipse after the installation has terminated - just close it.
1. Checkout eMoflon developer workspace
1. Copy the following PowerShell script to a local directory: /org.moflon.doc.WorkspaceConfiguration/autoTestRunner/eMoflonTestRunner.sample.ps1
1. Customize the script by following the instructions in the script.
 * If you plan to use your PC while the tests are running, it may be a good idea to reduce the priority of the launched Eclipse instances via the appropriate configuration parameter.
1. Open a PowerShell and run the script. 
 * Please verify that the shown configuration matches your expectations (selected workspaces etc.)
 * In case of doubt, run the script with only few/small test workspaces (e.g., *Democles0*)