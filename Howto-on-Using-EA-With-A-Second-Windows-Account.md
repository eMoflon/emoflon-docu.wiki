Sometimes it may be necessary to create a second Windows user to use the eMoflon EA addin.
This page describes the necessary steps to necessary to continue interoperation with eMoflon.

In the following, we assume 
* that your domain/PC name is **MyPC** 
* that your new local user name is **NewUser**
* that your Redmine user name is **RedmineUser**
* that your EA.exe is located at **C:\Program Files (x86)\Sparx Systems\EA\EA.exe**
* that your EA test file is located at **C:\Users\NewUser\myEAPfile.eap**
* (optional) that your SlikSVN.exe is located at **C:\Program Files\SlikSvn\bin\svn.exe**

## Step 1: Create a new Windows user **NewUser**

## Step 2: Start EA from the command-line

1. Open a terminal (*cmd.exe*)
2. Enter the following command:
`runas /user:MyPC\Newuser /savecreds "C:\Program Files (x86)\Sparx Systems\EA\EA.exe C:\Users\NewUser\myEAPfile.eap"`
 * /savecreds causes Windows to cache the password 

## Step 3: Create a batch script to start EA
If you want to be able to open EAP files with a single click, you may also create a batch script from the command shown above:

1. Create a batch file, e.g. *runEA.cmd*.
2. Open the file and add the following line:  
`runas /user:MyPC\Newuser /savecreds "C:\Program Files (x86)\Sparx Systems\EA\EA.exe %1"`
 * The parameter **%1** refers to the first parameter of the batch script if you use the command in a shell script.
3. Now, you may open an EAP file as *NewUser* 
 * by dragging and dropping an EAP file onto the batch script or
 * by choosing *runEA.cmd* as default handler for EAP files.

## (Optional) Step 4: Configure SlikSVN for managed EAP files
To work with managed EAP files, SlikSVN has to be configured to work with **NewUser**.

1. Open the file *%APPDATA%/Subversion/servers* (Windows 8), *%APPDATA%/Roaming/Subversion/servers* (Windows 7) with a text editor.
2. Create a new group in the **[groups]** section:
`kom = http://dev.kom.e-technik.tu-darmstadt.de`
3. Create a new section for this group just below:
`[kom]
username = RedmineUser`
4. Test your setup as follow:
 * Open a shell as **NewUser**
 * Now run:
`"C:\Program Files\SlikSvn\bin\svn.exe" info --xml --incremental https://dev.kom.e-technik.tu-darmstadt.de/svn/es_emoflon/trunk/org.moflon.core.languages.specification/`
 * You should be asked for the password of your Redmine account.
 * The command should return an XML snippet with information about the particular SVN repository.
5. Now you may open you managed EAP file as *NewUser* using SlikSVN.