## Accomplished Tasks
* **RK**
   * Selective building (only RepoBuilder)
   * Validation of LiteralExpressions
   * Update version number of plugins #348
   * EA usability #439, #425
   * Handbook #391, #403
   * #418
   * describe save actions #391
   * Improved handling of PSF files -> foster bootstrapping
   * describe deprecation of CodeGen2 #430
* **GV** 
   * Improved generated error messages #436
* **GK**
   * Implement validation during code generation correctly
* **EL** 
   * Test new SynchronizationHelper constructor #438

## Top-Priority Tasks
   * Handbook
     * update EA screenshots 
     * add note that EA 12 is now supported
     * check for consistency -> Has anything changed due to Democles?
     * check example wizards #435
   * **GK** Improve validation? Fix bugs related to TTC?
   * **GV** Analyze Democles for performance bottlenecks (e.g., MOSLCodeAdapter seems to pose some problems -> Profiling)
   * **GV** Improve search plan generation
   * **GV** Use StatusAdapter to display validation errors in a more convenient way??
   * **GV** Integrate LiteralExpressionResolver in one of the other projects (as suggested)
   * Towards modularizing eMoflon
      * **GV,EL?** Begin to split some of the heavy projects, e.g. MoflonIdeUI, MoflonIdeCore
   * **If possible** Preparation of eMoflon Demo 
      * compile are demo session that shows all components of eMoflon: DSL development, Ecore, SDMs, TGGs, Textual Syntax(?), Unparsing,...
      * possible inspiration/source of material: MBSE@Zühlke

## Other Tasks
   * Consistency Check & Link Creation (Create missing Correspondence graph)
   * Filter for SDM visualization
   * Textual Syntax 
      * should be working again for the next release
      * check handbook
   * Planning for eMoflon 2.0 
      * What features are missing?
      * Focus on Usability? Reliability?
   * A tiny demo specification of TGGs (#402)
   * Deployment Process 
      * Should not block the Eclipse UI thread (Greg: this is the most annoying 'feature')
      * Should be able to cancel the process (with quick reaction)
      * Maybe use default 'export' functionality to build the update site?
   * Workspace Checkout 
      * Should be able to cancel the process (with quick reaction)
      * Window should not freeze while EA is exporting projects (show progress bar)
   * Modularize eMoflon 
      * rename plugins to have common prefix org.moflon and to reflect the module structure (#372)
   * Ship source code with eMoflon (#389)
   * Target Platform Mechanism --&gt; configure versions of eMoflon to build a particular state of eMoflon 
      * necessitates that we are able to provide different versions of eMoflon on our update site
   * Update eMoflon Builders (one last time :-) ) 
      * resolve dependencies between projects -&gt; re-enable auto-build for repository projects
      * allow to use Ecore models in non-plugin projects

## Postponed/Completed before Hacker Days
   * Possible small project for IREP intern
   * Get rid of CodeGen2 (#404)
     * **RK** We want to keep CodeGen2 for a while. As a compromise, we have built a separate feature for CodeGen2