## Participants
 * Roland Kluge **RK**
 * Sascha Edwin Zander **SEZ**
 * Erhan Leblebici **EL**
 * Lars Fritsche **LF**
 * Lars Kliegel **LK**

## Planned tasks

**RK**:
 * Work on reachability analysis
   * Integrate reachability analysis into build process #120
 * Create tentative build process for MOSL-GT
 * **DONE** Polish handbook to be able to create the handbook as a single file 
 * **DONE** Restrict eMoflon property page to only eMoflon problem markers #42
 * **DONE** Work on CSP features: Extend default library? 
    * Only first(?) CSP constraint gets validated in MocaToMoflon bug eMoflon-SDM #54 
    * Wrong generated constraint template for SDM-CSPs #53
 * **DONE** Add signing to documented eMoflon build process #136
 * **DONE** Minimize dependencies in Manifest.MF #67
 * **DONE** Add facility for dumping control flow structure #161
 * **DONE** Setup continuous integration for emoflon-docu (see https://github.com/eMoflon/emoflon-docu)

**EL**
 * Work on reachability analysis (cf. RK)
 * Work on eMoflon.ibex
   * immigrate ILP solving to Gurobi API (necessary for Mac OS)
   * investigate recently implemented attribute constraints metmaodel in TGGs
   * implement search plan for attribute constraints

**LF**
 * Finish CSP Editormodel to Internal model 
 * Implemented first draft for CSP solving within eMofloon - ibex

**SEZ**
 * fixed Issue #142
 * fixed problems in the GT Codeadapter
 * created new Rules for the GT Codeadapter