## Participants
* 2016-04-28: AA, RK, EL, Sascha Z. (SZ), Lars F., Frederick S.
* 2016-04-29: (AA), RK, EL, GV, SZ, Lars K., Frederick S.

## Done Tasks
* **RK** What project is org.moflon.doc.handbook.99_gettingStarted? eMoflon-Handbook
  * Moved to attic
* **AA** Handbook: Discontinue documentation for Part 5 #693 
* **AA** Major reengineering of delta editor
* **AA** Major revision of handbook for TGGs (Part 4). Now using MOSL TGG.
* **RK** Build up a list of (current / previous) eMoflon developers
   * Also add Uni Paderborn (-> Tony) as contributor to eMoflon)
   * Mark TU Darmstadt/ES more clearly as project leaders.
   * Now available on start page: http://www.emoflon.org/emoflon/
* **AA,RK** Update logo (Homepage, EA addin (dialogs, installer))
   * Replace old eMoflon icon with new one #539  (already done before)
   * In Windows 8, the eMoflon logo appears ugly in the task bar because of a too low resolution.
* **RK** Bugfixes in EA status parser
* **RK** [Handbook] change Eclipse update site for installation in Part 1, Chapter 1.1 #691 
* **RK** Establish WorkspaceUIHelper in org.moflon.ui to get rid of UI dependencies in WorkspaceHelper #702 
* **FD/RK** Update or remove complex attribute constraints
* **RK** Host beta and release update sites on Github? #704 
* **AA** Problem while visualizing demo example #699 
* **AA,EL** Start to document TGG MOSL
* **RK** Correct metamodel entries in moflon property files #563 (CHECKED AGAIN)
* **RK** Fix sub-package resolution for SDM-CSPs #680 
* **RK** Transmission of validation errors to EA #383
* **SZ** Validation rule: OV names must be unique #666
* **SZ** ValidationRule: You must have at least one corr type #683  
* **SZ** Validation rule for MOSL: no ++ for abstract types #661 
* **SZ** ValidatonRule: no cyclic refinement (remove current rule from scope of refinements) #685 
* **GV** Improvements of the new build process (not yet complete)
* **RK,GV** Short discussion about the planned Xtext based textual syntax for SDMs
* **RK,GV** Democles pattern matcher now available as a set of plugins (besides the single jar file, which will be removed in the future)
* **EL** Finalized handbook chapter on triple graph grammars
* **LK,EL** Converted two of four test suites to MOSL
* **LF** Provided a compiler for consistency checks with triple graph grammars, started with the implementation of an algorithm thereof
* **SZ** Become acquanted with TGG MOSL, add Validation Rules
* **LK** Convert existing test suites to MOSL   

## Done Before
* [EA] Addin window too large #586 
* Generate quick-info from Moca tree of metamodel projects #477 
* [EA] SDM: Add option to create 0..1 unidirectional composite EReference #463 
*  Support static imports in InjectionParser #678 
* [SDM] Use activity node name as method name for patterns #515 
 
## Postponed
 * Test and document importer
   * Importer: The importer blocks the UI #581
   * Importer: Add shortcut Alt+Shift+E,M #580 
 * Handbook on Overleaf with live links from the website? eMoflon-Handbook
#695 (Experimental)
 * [EA] Use a darker green for added elements #507 
 * STG Highlighting: https://github.com/eMoflon/emoflon/issues/687
 * **RK** Add short notice about coevolution support
 * **AA** Update wizard for final version of all projects in the handbook #700 

## Rejected
 * **RK** [EA] Introduce EnumExpression #242 
 * [EA] Sort expressions alphabetically #583 
 * [EA] SDM: Add option 'ForEach Story Node' to Quick Create Dropdown #593
 * **SZ** Validation/Scope rule for MOSL: options for rule extension #662 