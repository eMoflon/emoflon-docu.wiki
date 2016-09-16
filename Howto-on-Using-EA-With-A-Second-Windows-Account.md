Sometimes it may be necessary to create a second Windows user to use the eMoflon EA addin.
This page describes the necessary steps to necessary to continue interoperation with eMoflon.

In the following, we assume 
* that your domain/PC name is **MyPC** 
* that your new local user name is **NewUser**
* that your Redmine user name is **RedmineUser**
* that your EA.exe is located at **C:\Program Files (x86)\Sparx Systems\EA\EA.exe**
* that your EA test file is located at **C:\Users\NewUser\myEAPfile.eap**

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
