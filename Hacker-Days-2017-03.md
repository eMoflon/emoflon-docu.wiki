* **All**
  * Lessons learnt discussion on using TGGs for developing MOSL-GT
* **RK**
  * Get reachability analysis to work... (https://github.com/eMoflon/emoflon-tool/issues/120)
     * Reachability: Consider local variables as well? (https://github.com/eMoflon/emoflon-tool/issues/210)
     * Allow to disable the reachability analysis
  * Support Sascha with MOSL-GT
     * Code review
  * Clean solution for hacked removal of depedency from *org.moflon.ide.ui* to Democles validation
  * Report missing validation methods to GV (cf. https://github.com/eMoflon/emoflon-examples/blob/master/democles/SimpleGraphLanguage/src/SimpleGraphLanguage/SimpleGraphInterpreterTest.java#L273)
  * Check whether the current interpreter (0.5.0) is really able to handle NACs properly
  * Postponed:
     * Try to integrate Democles 0.5.0 (https://github.com/eMoflon/emoflon-tool/issues/194)
     * Set up basic structure for EA-to-MOSL-GT trafo

* **EL**

   * Test maintenance
   * Efficiency improvements on consistency checking with TGGs
   * Foundational work for incremental consistency checking
   * First experiments with TGGs operating on the pattern matcher Democles 

* **LF**
   * Schema.tgg Packages are now generated with a <project name> prefix
   * Renamed CSP packages within our developer workspace to be more consistent
        * Fixed all test workspaces
   * Implemented marked patterns for ibex to check if elements have already been translated

* **SZ**
   * Work on minimal working example for MOSL-GT (support for black-only patterns)
        * Added ExpressionBuilder and LinkVariableBuilder
        * Setup the Register for patterns
        * Switched the execution Position for the Codetransformer
   * Fixed issue [215](https://github.com/eMoflon/emoflon-tool/issues/215)

## Lessons learnt discussion on using TGGs for developing MOSL-GT
 * 20-30 TGG rules covered 40% of the SDM language
 * Build time was 5-6min
   * The build time increased dramatically after adding 2-3 dependencies to Democles models (pattern specification,...), which reside inside a bundle.
   * This was the major problem!
 * Refinement hierarchy was 4-6 levels, 70% of TGG rules were *abstract*
 * Obscure behavior: /gen folder is filled step by step, then (shortly before 100%) emptied, then a runtime error is thrown.
 * **Ideas:**
   * In *ResourceFillingMocaToMoflonTransformation*, a distinction is made between *exported* and *non-exported*. How does this work?
   * Maybe a problem due to a mismatch of the NS-URIs?
   * Properly set *additional dependencies*?
   * Avoid several nested Eclipse instance.
 *