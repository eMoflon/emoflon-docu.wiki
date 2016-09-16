**This page is still under construction/discussion**

## Plugin Version Structure

The version number of Eclipse plugins and features is composed of 3 integers and 1 string in the format **M.m.s.q**, where

* M is called the major (version) number
* m is called the minor (version) number
* s is called the service (version) number
* q is called the qualifier

## Change Effects 

### On plugin level
(cited from [here](http://wiki.eclipse.org/index.php/Version_Numbering))

* Major segment indicates *[breakage in the API](http://wiki.eclipse.org/Evolving_Java-based_APIs_2)*
 * Remove public methods that belong to the API (i.e. are located in an exported package)
   * **Note:** Any public API element (class, method, field,...) should not be removed immediately but be marked as @Deprecated. After at least one more major release, the method may be removed.
   * Note: Extending the public API is always binary compatible and therefor either a minor or a service change.
 * Modify PSF file
* Minor segment indicates "externally visible" changes
 * **In general:** Everything that is neither a major nor a service change
 * Major code rework
 * BREE (Bundle-RequiredExecutionEnvironment) changes
 * Significant performance changes
* Service segment indicates bug fixes and the change of development stream 
 * **In general:** changes that are not visible in the public API
 * Changes to MANIFEST.MF
 * Documentation changed
 * Compiler options changed
* Qualifier segment indicates a particular build
 * Use the default behavior: build date.


### On feature level
(cited from [here](http://wiki.eclipse.org/index.php/Version_Numbering))

* Increment the feature's **major number** if **any** contained plug-in or feature increases their **major number**
* Otherwise, increment the feature's **minor number** if **any** contained plug-in or feature increases their **minor number**
* Otherwise, increment the feature's **service number** if any contained plug-in or feature increases their **service number**.

## Changing versions in Eclipse plugins

* Navigate to the file **META-INF/Manifest.MF** in the plugin that you want to update
* Change the 

## Changing versions in EA
The version of the EA addin can be changed as follows:

* Navigate to project **EAEcoreAddin**
* Open the file **AssemblyInfo.cs** (located below the *Properties* nodes)
* Modify the **AssemblyVersion** and **AssemblyFileVersion** attributes (difference is explained [here](https://support.microsoft.com/de-de/kb/556041/en-us))
 * Please also check that the copyright statement *AssemblyCopyright* contains the correct year (from time to time).
* Leave a note on the change that you performed in the file **MoflonIdeFeature/changesSinceLastDeployment.txt**

## When deploying eMoflon (beta/release/..., anything that will be publicly visible)

* Consult the file **MoflonIdeFeature/changesSinceLastDeployment.txt** and determine the most significant change of a version number
* Adjust the version number of the feature accordingly (see above)
* Adjust the version number in *MoflonUpdateSite/site.xml*

## Semantic Versioning

* Use the following versioning scheme: X.Y.Z
  * if necessary, add build utility-specific metadata with a plus: X.Y.Z+(identifier*), e.g., 1.0.0+201501011534
  * if necessary, add pre-relase information, using a hyphen: X.Y.Z-(identifier*), e.g., 0.9.9-alpha
* **Semantics**
  * X = MAJOR revision
    * introducing backwards **incompatible** changes
    * set Y,Z=0
  * Y = MINOR revision
    * introducing backwards compatible **new features**
    * set Z=0
  * Z = PATCH revision
    * introducing backwards compatible **bugfixes**
* **Use deprecation**
  * Do not immediately remove public API methods/classes but mark them as deprecated for at least one revision.


For more details, see [here](http://semver.org/).

## Resources
* [Semantic Versioning](http://semver.org/)
* ["A successful Git branching model"](http://nvie.com/posts/a-successful-git-branching-model/)
   * Implemented in the toolkit git-flow
* [Eclipse: Version Numbering](http://wiki.eclipse.org/index.php/Version_Numbering)