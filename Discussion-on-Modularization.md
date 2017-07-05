## General questions on why and what

What exactly is a module?  What are we currently restructuring?  I see the following partially orthogonal worlds:

1. SVN structure (where is the stuff checked in?)
2. EAP structure (what is grouped together in the same EAP?)
3. Eclipse workspace structure (what is in the same PSF/workspace?)
4. Naming convention (what has the same prefix in its name?)
5. Modules at installation time (what can be installed separately?)

Does anyone see any other dimension?  Do we want to focus on only one of these first?  Or a selection thereof?  

What are our goals for the restructuring?  Why are we doing it and what do we want to achieve?

I'm normally for "hit the road and start running" but in this case I think we should invest some time to plan a bit so we don't have to do this next year again.

Here's an attempt to state our short and long term goals: [Our Goals] (1.1 Goals For Modularization)

### Comments, discussion

From my (Greg's) perspective, 3) would be the most important aspect. I experienced two major barriers for an effective tool development caused by the single 'dev workspace' monster: (i) the introduction of (instable) new modules, (ii) considerable build time for 50 projects. Regarding point 2), I consider the separation of the TGG compiler from the CoreLanguages as the most important task. The functionalities of the MoflonIdeUi project should be split as well.
* **AA** I fully agree - how about we start with (2) and (3) as these are connected? Please find the discussion here: [Our Workspaces] (1.2 Our Workspaces).

**AA** Here is a first attempt to state concrete action items and some technical issues I'm still worried about: [Action Items] (1.3 Action Items)

## Workspaces

1. SDM Development:  everything we need to generate Java code from our specifications.

2. TGG Development: everything we need to generate SDMs from TGGs

3. IDE Development: everything else?


What do you think of having exactly one EAP file for each of these workspaces?  Depending on how active development is we can decide to use EA SVN or not.

### Comments, discussion

**AA**: too many workspaces and too many EAPs is also counter productive!

**GV**: You are right that too many EAPs would be counterproductive. The categorization above (SDM, TGG, rest) would be more or less OK. There are 2 projects that do not really fit into this categorization, namely: MoflonPropertyContainer and MocaToMoflonTransformation. They belong to the 'core' technologies (and not to the SDM compilation), although Moca2Moflon is a transformation and not a specification language (Ecore, SDMLanguage, TGGLanguage). Regarding the SDM part, I used two EAPs (runtime vs. compiler) to support an interpreter setup in the future.
* **AA** I would say both projects could be seen as belonging to IDE (core).  They are both concerned with connecting our frontends and configuring the entire process.

**AA**: if we agree on just 3 EAPs, then we could introduce in two of them a "Dependencies" group.  This should contain all "external" metamodels, which have to be maintained to reflect any changes.  I don't see any better solution here but this should be doable if we keep it to a minimum.
 * **RK**: I would not mind to have more than one EAP file per workspace and I would decide that on a case-by-case basis.

**AA**: we could split IDE Dev further into IDE-Core Dev and IDE-Ui Dev (or backend/frontend).  I'm not sure if this is necessary and not over engineering. 

**AA**: When can we kick out all CodeGen2/Fujaba stuff? Who/what are we waiting for?!
 * **RK**: What about the pending migration of IMoTEP? Apart from IMoTEP, I don't think we have more 'clients' that rely on Fujaba.

**RK**: If we could avoid to use EA SVN, then we would get rid of the trouble of setting up SlikSVN. However, if I am right, *not* using EA SVN could lead to race conditions, right?
* **AA** not using EA SVN makes working together on the same EAP harder. 

## Action Items
Here are the concrete next steps we could take towards modularising our dev workspace.  Risks and technical challenges or questions that must be cleared are listed as well.  An important point is not to do too much in a single step:

1.  Check out the current complete dev workspace and split it into three parts as we have discussed.  I think this is already challenging and fine granular enough.

2.  For each of the 3 dev workspaces, the following tasks have to be carried out:
 * Do EAP files have to be merged? Split or reorganised?  Can the same exact content of the workspace be checked out automatically from a psf file?  Can dependencies between EAPs be kept to a minimum?  All dependencies in EAPs should be handled uniformly.
 * Can code be generated for the workspace? This is something that should work in theory but has not been tested!  I'm almost certain that this will not work immediately.
 * Does the workspace compile after code generation?
 * Can one start emoflon?
 * Can one deploy?
 * Do all tests in run for the last two points?

If all these points have been completed I would suggest a test phase in which all stakeholders work with the new structure and see if it is feasible and makes sense.  Renaming and further restructuring can and should be postponed for a while.

## Status Quo of EAP files (~ 2015-12-05)

* org.moflon.core.backend.specification.eap
  * **Export=False** org.moflon.sdm.compiler.democles.validation.result
  * MoflonPropertyContainer
  * org.moflon.core.mocatomoflon
  * org.moflon.ide.visualization.dot.language
  * org.moflon.ide.visualization.dot.sdm
  * org.moflon.ide.visualization.dot.sdmpatterns
  * org.moflon.ide.visualization.dot.tgg
  * org.moflon.ide.visualization.dot.tgg.runtime
  * org.moflon.ide.visualization.dot.tgg.runtimepatterns
* org.moflon.core.ecore2mocaxmi.specification.eap
  * org.moflon.core.ecore2mocaxmi
* org.moflon.core.languages.specification.eap
  * Ecore
  * MocaTree
  * org.moflon.core.moca.processing
  * SDMLanguage
* org.moflon.ide.metamodelevolution.specification.eap
  * org.moflon.ide.metamodelevolution.core
* org.moflon.sdm.constraints.validation.eap
  * **Export=False** DepthFirstSearchGraph
  * **Export=False** Sequencer
  * **Export=False** org.moflon.sdm.compiler.democles.pattern
  * **Export=False** org.moflon.sdm.compiler.democles.validation.result
  * **Export=False** org.moflon.sdm.compiler.democles.validation.scope
  * **Export=False** org.moflon.sdm.democles.literalexpressionsolver
  * org.moflon.sdm.constraints.constraintstodemocles
  * org.moflon.sdm.constraints.democles
  * org.moflon.sdm.constraints.operationspecification
  * org.moflon.sdm.constraints.scopevalidation
* org.moflon.sdm.runtime.democles.specification.eap
  * **Export=False** org.moflon.sdm.runtime.democles
  * **Export=False** org_gervarro_democles_specification_emf
  * **Export=False** org_gervarro_democles_specification_emf_constraint_emf
  * **Export=False** org_gervarro_democles_specification_emf_constraint_relational
  * org.moflon.core.dfs
  * org.moflon.sdm.compiler.democles.pattern
  * org.moflon.sdm.compiler.democles.validation.controlflow
  * org.moflon.sdm.compiler.democles.validation.result
  * org.moflon.sdm.compiler.democles.validation.scope
  * org.moflon.sdm.democles.literalexpressionsolver
* org.moflon.tgg.specification.eap
  * org.moflon.tgg.runtime
  * org.moflon.tgg.language
  * org.moflon.tgg.cspcodeadapter
* org.moflon.sdm.compiler.democles.specification
  * **Export=False** org.moflon.sdm.runtime.democles
  * **Export=False** org_gervarro_democles_specification_emf
  * **Export=False** org_gervarro_democles_specification_emf_constraint_emf
  * **Export=False** org_gervarro_democles_specification_emf_constraint_relational
  * org.moflon.core.dfs
  * org.moflon.sdm.compiler.democles.pattern
  * org.moflon.sdm.compiler.democles.validation.controlflow
  * org.moflon.sdm.compiler.democles.validation.result
  * org.moflon.sdm.compiler.democles.validation.scope
  * org.moflon.sdm.democles.literalexpressionsolver
* org.moflon.sdm.runtime.democles
  * org.moflon.sdm.runtime.democles
  * org_gervarro_democles_specification_emf
  * org_gervarro_democles_specification_emf_constraint_emf
  * org_gervarro_democles_specification_emf_constraint_relational
* org.moflon.ide.ui/resources/defaultFiles/EAEMoflon.eap
  * Ecore
  * MocaTree

## New Workspaces after Modularization

### Meta
 * org.moflon.deployment.feature
 * org.moflon.deployment.pdefragment
 * org.moflon.deployment.updatesite
 * org.moflon.doc.workspace.configuration

### Core + SDM
 * MocaTree
 * MoflonPropertyContainer
 * SDMLanguage
 * org.moflon.core.backend.specification
 * org.moflon.core.dfs
 * org.moflon.core.ecore2mocaxmi
 * org.moflon.core.ecore2mocaxmi.specification
 * org.moflon.core.injection
 * org.moflon.core.languages.specification
 * org.moflon.core.moca.processing
 * org.moflon.core.mocatomoflon
 * org.moflon.core.utilities
 * org.moflon.sdm.compiler.democles
 * org.moflon.sdm.compiler.democles.pattern
 * org.moflon.sdm.compiler.democles.specification
 * org.moflon.sdm.compiler.democles.validation.controlflow
 * org.moflon.sdm.compiler.democles.validation.result
 * org.moflon.sdm.compiler.democles.validation.scope
 * org.moflon.sdm.compiler.eclipse
 * org.moflon.sdm.constraints.codegenerator
 * org.moflon.sdm.constraints.constraintstodemocles
 * org.moflon.sdm.constraints.democles
 * org.moflon.sdm.constraints.operationspecification
 * org.moflon.sdm.constraints.scopevalidation
 * org.moflon.sdm.constraints.validation
 * org.moflon.sdm.controlflow.reversenavigation
 * org.moflon.sdm.democles.literalexpressionsolver
 * org.moflon.sdm.democles.patternmatcher
 * org.moflon.sdm.runtime.democles
 * org.moflon.sdm.runtime.democles.specification
 * org.moflon.validation.validationplugin

### TGG
 * org.moflon.tgg.cspcodeadapter
 * org.moflon.tgg.language
 * org.moflon.tgg.runtime
 * org.moflon.tgg.specification

### IDE + Rest
 * org.moflon.ide.core
 * org.moflon.ide.eaaddin
 * org.moflon.ide.editor
 * org.moflon.ide.plugins
 * org.moflon.ide.ui
 * org.moflon.ide.workspaceinstaller.psf
 * org.moflon.testing.autotester
 * org.moflon.testing.testframework

## IDE Co-Evolution
 * org.moflon.ide.metamodelevolution.core
 * org.moflon.ide.metamodelevolution.feature
 * org.moflon.ide.metamodelevolution.specification

## IDE Vis
 * org.moflon.ide.visualization.abstractsyntaxviewer
 * org.moflon.ide.visualization.dot.language
 * org.moflon.ide.visualization.dot.sdm
 * org.moflon.ide.visualization.dot.sdmpatterns
 * org.moflon.ide.visualization.dot.tgg
 * org.moflon.ide.visualization.dot.tgg.runtime
 * org.moflon.ide.visualization.dot.tgg.runtimepatterns
 * org.moflon.ide.visualization.feature
 * org.moflon.ide.visualization.specification

## Concrete distribution of the workspace (FOR DOCUMENTATION PURPOSES ONLY - MAY BE OUTDATED)

**RK** This is now an updated distribution of the existing projects onto the to-be-created workspaces.

* **CoreLanguages** is being split into...
 * org.moflon.core.ecore.specification
 * org.moflon.core.moca.specification
 * org.moflon.sdm.language.specification
 * org.moflon.tgg.language.specification


* eMoflon Core **org.moflon.core** [All parts that are required to use eMoflon without Eclipse]
 * **NEW** [Spec] *org.moflon.core.ecore.specification*
 * **NEW** [Spec] *org.moflon.core.moca.specification*
 * Moca *org.moflon.core.moca.processing*
 * MocaTree *org.moflon.core.moca.tree*
 * org.moflon.core.utilities
 * DepthFirstSearchGraph *org.moflon.core.dfs*
 * MocaToMoflonTransformation *org.moflon.ide.mocatomoflon*
   * *RK* Has to be migrated to different/separate EAP, currently in MoflonBackend
 * MoflonPropertyContainer *org.moflon.ide.propertycontainer* 
   * *RK* Has to be migrated to different/separate EAP, currently in MoflonBackend

* eMoflon SDM **org.moflon.sdm**
 * eMoflon SDM Specification **org.moflon.sdm.language**
   * **NEW** [Spec] org.moflon.sdm.language.specification
    * SDMLanguage *org.moflon.sdm.language*
 * eMoflon SDM Compiler (engine independent, Eclipse-specific) **???**
    * SDMCompiler *org.moflon.sdm.compiler.eclipse*
 * eMoflon SDM (Democles) Runtime **org.moflon.sdm.runtime**
   * ControlFlow *org.moflon.sdm.runtime.democles*
    * [Spec] MoflonRuntime *org.moflon.sdm.runtime.democles.specification* 
      * **VG**: I would not integrate this. An interpreter would only need this runtime, but nothing from the compiler
 * eMoflon SDM Democles Compiler **org.moflon.sdm.compiler.democles**
   * DemoclesCodeGenerator *org.moflon.sdm.compiler.democles*
    * DemoclesPatternMatcher *org.moflon.sdm.democles.patternmatcher*
    * LiteralExprResolver *org.moflon.sdm.democles.literalexpressionresolver* 
      * **VG** -> This could probably be integrated into another project.
    * ScopeValidation *org.moflon.sdm.compiler.democles.validation.scope*
    * SDMLanguageToDemocles *org.moflon.sdm.compiler.democles.pattern*
    * Sequencer *org.moflon.sdm.compiler.democles.validation.controlflow*
    * [Spec] Validation *org.moflon.sdm.compiler.democles.specification*
    * ValidationResult *org.moflon.sdm.compiler.democles.validation.result* 
 * eMoflon SDM Fred's attribute handling framework (Democles-specific, IDE independent, optional Democles compiler module) **???**
   * AttributeConstraintDemoclesCodeGenerator *org.moflon.sdm.constraints.codegenerator*
    * AttributeConstraintScopeValidation *org.moflon.sdm.constraints.scopevalidation*
    * AttributeConstraintToDemocles *org.moflon.sdm.constraints.constraintstodemocles*
    * AttributeConstraintValidation *org.moflon.sdm.constraints.validation*
    * DemoclesAttributeConstraints *org.moflon.sdm.constraints.democles*
    * DemoclesAttributeConstraintSpecification *org.moflon.sdm.constraints.operationspecification*
 * eMoflon SDM bidirectionally navigable links by Tony (Democles-specific, IDE independent, optional Democles compiler module, required by the TGG compiler) **???**
   * ReverseLinkNavigationDemoclesCodeGenerator *org.moflon.sdm.controlflow.reversenavigation*
 * MoflonValidationPlugin 
   * **RK:** split into UI/EA/core part?


* eMoflon TGG *org.moflon.tgg*
 * **NEW** [Spec] *org.moflon.tgg.language.specification*
 * CSPCodeAdapter *org.moflon.tgg.cspcodeadapter* 
   * **RK** only dependents are MocaToMoflonTransformation and IdeCore
 * TGGLanguage *org.moflon.tgg.language*
 * TGGRuntime *org.moflon.tgg.runtime*
 * DebugLanguage *org.moflon.tgg.debug.language* 
 * org.moflon.ide.debug.core *org.moflon.tgg.debug.core*
 * [Spec] org.moflon.ide.debug.specification
 * org.moflon.ide.debug.ui *org.moflon.tgg.debug.ui*

* eMoflon IDE **org.moflon.ide**
 * CheatSheetTutorial (Tutorial) *org.moflon.ide.tutorial.instructions*, *org.moflon.ide.handbook.examples* 
   * **RK:** split into handbook examples and tutorial --- We could also move the handbook-related parts to the handbook workspace!?
 * [Spec] TutorialValidation (Tutorial) *org.moflon.ide.tutorial.validation.specification*
 * TutorialValidationRules *org.moflon.ide.tutorial.validation.rules*
 * DotLanguage *org.moflon.ide.visualization.dot.language*
 * DotToSDMLanguageTGG *org.moflon.ide.visualization.dot.sdm*
 * DotToTGGTGG *org.moflon.ide.visualization.dot.tgg*
 * Linkbrowser *org.moflon.ide.visualization.linkbrowser*
 * MoflonAutoTestPlugin *org.moflon.ide.deployment*
   * *org.moflon.ide.autotesting* 
   * *org.moflon.ide.workspaceinstaller* 
   * *org.moflon.ide.deployment*
 * [Spec] MoflonBackend *org.moflon.ide.?????(properties).specification*
 * MoflonIdeCore 
    * *org.moflon.ide.injection*
    * *org.moflon.ide.utils* <- AbstractBuilder
    * *org.moflon.ide.building*
       * *org.moflon.ide.ea.building*
       * *org.moflon.ide.sdm.building*
       * *org.moflon.ide.tgg.building*
       * *org.moflon.ide.moca.building* <- Antlr stuff
    * *org.moflon.ide.visualization.dot* -> integrate with other dot stuff
    * *org.molfon.ide.tgg.tie* 
 * MoflonIdeFeature *org.moflon.ide.deployment.feature*
 * MoflonIdeUi *org.moflon.ide.ui*
   * Split *org.moflon.ide.ui.admin.handlers*
   * *org.moflon.ide.ui* <- DirtyProjectDecorator, UIActivator, MoflonPerspective, org.moflon.ide.ui.saveaction, WizardUtil
   * *org.moflon.ide.tgg.ui* <- IntegrationNature
   * *org.moflon.ide.sdm.ui* <- RepositoryNature
   * *org.moflon.ide.ea.ui* <- MetamodelNature, org.moflon.ide.ui.admin.wizards.metamodel
   * *org.moflon.ide.mosl.ui* <- MOSLNature, org.moflon.ide.ui.admin.assist.mosl, org.moflon.ide.ui.admin.editors.mosl, org.moflon.ide.ui.admin.wizards.mosl
   * *org.moflon.ide.moca.ui* <- AntlrNature, org.moflon.ide.ui.admin.editors.antlr, org.moflon.ide.ui.admin.wizards.moca
   * *org.moflon.ide.injection.ui* <- org.moflon.ide.ui.admin.editors.injection
   * *org.moflon.ide.velocity.ui* <- org.moflon.ide.ui.admin.editors.misc
   * 
 * MoflonIdeUpdateSite *org.moflon.ide.deployment.updatesite*
 * MoflonPDEFragment *org.moflon.ide.deployment.pdefragment*
 * MoflonTestFramework *org.moflon.ide.testing.framework*
 * MoflonTextEditorFramework *org.moflon.ide.editor*
 * MOFLON2EAEcoreAddin *org.moflon.ide.eaaddin*
 * [Spec] MOSL *org.moflon.ide.mosl.specification*
 * MOSLCodeAdapter *org.moflon.ide.mosl.codeadapter*
 * org.moflon.doc.WorkspaceConfiguration
 * org.moflon.ide.metamodelevolution (*still to come*)


* Handbook
 * handbook projects (Already named appropriately, *org.moflon.handbook* or so...)


* [**KILL**] CodeGen2
 * CodeGen2
 * Ecore2FujabaTransformation
 * **RK** Also: remove the CodeGen2 option from moflon properties
 * **RK** Also: remove Runtime from org.moflon.core.utilities

## Feature-based view of eMoflon
This is a feature- (not plugin-)based decomposition of eMoflon
* Core (feature)
 * Moflon MocaTree (P/MocaTree, P/org.moflon.core.moca.processing)
 * Moflon Auto checkout (P/org.moflon.testing.autotester)
 * Moflon EcoreUtils (auxiliary data structures; purely structural; P/org.moflon.core.ecoreutils)
 * Moflon Properties (P/org.moflon.core.propertycontainer)
 * Moflon Utilities (P/org.moflon.core.utilities; keep this small!!!)
 * Moflon Eclipse Plugin Utilities (P/org.moflon.ide.plugins)
 * Moflon IDE (dirty projects+git+ProjectNatureAndBuilderConfiguratorTask+MoflonBuilderUtils+Clean/FullBuild; P/org.moflon.ide.core; BLOB!)
 * Moflon UI (MoflonPerspective+AntlrTextEditor+StringTemplateTextEditor+InjectionEditor+Handlers+Parser/Unparser+Preferences/Properties
 * Moflon Viz Core (Languages)
 * Moflon Viz (Abstract Syntax, Ecore)
 * Moflon EMF codegen (P/org.moflon.ide.core -> "RepositoryBuilder" but without MOSL-GT/TGG)
 * Moflon Antlr support (P/org.moflon.ide.core; TBD)
 * Editor (MoflonTextEditor+Antlr+StringTemplate+Moca; P/org.moflon.ide.editor; TBD)
 * Injection (P/org.moflon.core.injection, P/org.moflon.core.moca.inject; should be merged)
   * Also in P/org.moflon.ide.core: JavaFileInjectionExtractor
 * PSFs (Demo+Handbook)
 * Democles Compiler (MetamodelLoader+MoflonClassGeneratorAdapter; P/org.moflon.sdm.compiler.eclipse)

* Developer Tools (feature)
 * Signing (P/org.moflon.deployment.signing)
 * Docu (P/org.moflon.doc.workspace.configuration; OR: put it in GitHub wiki?)
 * PSFs (testing)

* MOSL Core (feature; separate to avoid Xtext dependency in Core)
 * P/org.moflon.ide.mosl.core; TBD: What is the current state?

* MOSL-GT (feature)
 * MOSL-GT: XText language 
 * MOSL-GT UI: Editor etc.
 * MOSL-GT Transformation: XText to CF (and back?)
 * MOSL-GT IDE: (MOSLGTBuilder/Nature, from P/org.moflon.core.injection)
 * SDM compiler (pattern+controlflow+validation.result+eclipse; Whatever is needed)
 * Democles Compiler (MetamodelLoader; P/org.moflon.sdm.compiler.eclipse)
 * Control Flow (P/org.moflon.sdm.runtime.democles)
 * CSP-Style Attribute Constraints (by Fred; P/org.moflon.sdm.constraints.*)
 * Reverse Navigation (P/org.moflon.sdm.controlflow.reversenavigation; TBD)
 * Democles pattern matchern (P/org.moflon.sdm.democles.patternmatcher; Facade)
  * Reachability (P/org.moflon.sdm.democles.reachability.javabdd)

* SDM and EA
 * DFS data structures (P/org.moflon.core.dfs) and search ()
 * Ecore to EA trafo (P/org.moflon.core.ecore2mocaxmi*)
 * EA to Ecore trafo (P/org.moflon.core.mocatomoflon)
 * EA addin (P/org.moflon.ide.eaaddin)
 * Validation to EA (P/org.moflon.validation.validationplugin)
 * Moflon IDE (.ea+MetaModelProjectUtil+ResourceFillingMocaToMoflonTransformation+RepositoryBuilder+Hooks); P/org.moflon.ide.core)
 * Moflon UI (ExportHandler+MetamodelWizard; P/org.moflon.ide.ui)
 * Viz (SDM)
 * SDM compiler (validation.scope?+eclipse(SDMEnhancedEcoreResource);whatever is no longer needed)
 * LiteralExpressionResolver
 * SDMLanguage

* TGG
 * Testframework (P/org.moflon.testing.testframework)
 * Moflon IDE (TripleGraphGrammarLoader; P/org.moflon.ide.core)
 * Editor (DeltaEditor; P/org.moflon.ide.editor; TBD)
 * Viz (TGG)
 * P/org.moflon.tgg.*

* To be removed/omitted
 * Metamodel Evolution Support (P/org.moflon.ide.metamodelevolution.*)
 * Velocity stuff