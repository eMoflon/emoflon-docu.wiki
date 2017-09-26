(The previous content has been removed and can be found in the history)

The next step in modularizing eMoflon is to decompose the existing code base into separate repositories.

## Important steps before decomposing eMoflon
* **Migrate to Democles 0.5.0**: This is really, really important to be able to merge with Ibex
* **Remove Antlr-based parsers (3 are in MoflonDev)**:
  * **Strategy:** Check in generated code (alongside .g files), then remove Antlr natures, then run tests.
  * AttributeConstraintsParser|Lexer.g: Will disappear together with EA
  * LiteralExpressionParser|Lexer.g: Will disappear together with EA, also very small, so could be handcoded?
  * XMLTreeGrammar.g: Used for TGG tests


## What not to migrate
  * StringTemplate editing support (e.g., due to https://marketplace.eclipse.org/content/liclipsetext)
  * Metamodel Evolution Support (P/org.moflon.ide.metamodelevolution.*)

## Suggestion for repositories

### Core
* **emoflon-core**: Moca, Properties, Injection, EcoreUtils PSF files
* **emoflon-core-ide**: Wizards, 
* **emoflon-core-ui**: Menus, Workspace Installer, Editors (Antlr, Stringtemplate)
* **emoflon-core-viz**: Dot,
* **emoflon-devtools**: Signing, Scripts, Docu, Test Workspace PSFs
* ?? *emoflon-core-mosl*: Core components of all MOSL languages

### GT
* **emoflon-gt-ide**: PSF files, build process
* **emoflon-gt-compiler**: compiler (no dependency to frontend
* **emoflon-gt-ui-controlflow**: XText control flow language + viz + ... (everything related to frontend)
* **emoflon-gt-ui-patterns**: XText pattern language 
* ?? *emoflon-gt-ipm* (tbd): GT interpreter based on incremental pattern matching


### TGG
* **emoflon-tie**: TGG language
* **emoflon-sdm** (for SDM and EA)
* **emoflon-ibex** (exists): Shared, eMoflon-specific component for ibex 
* **emoflon-ibex-viatra** (exists): Viatra specific component for ibex 
* **emoflon-ibex-democles** (exists): Democles-specific component for ibex 
* **emoflon-ibex-ui** (exists): Independent and reusable GUI component for Triple Graph Grammars 
* **emoflon-ibex-drools** (exists): Drools-specific component for ibex 
* **emoflon-ibex-tests** (exists)
* **emoflon-ibex-sirius** (exists): Viz
* **emoflon-ibex-henshin** (exists): eMoflon-to-Henshin

### Misc
* **emoflon-docu** (exists)
* **emoflon-tests** (exists): Tests for eMoflon compiler (SDM, CF, TIE)
* **emoflon-examples** (exists)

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
  * MOSL Core (feature; separate to avoid Xtext dependency in Core; P/org.moflon.ide.mosl.core; TBD: What is the current state?)

* Developer Tools (feature)
  * Signing (P/org.moflon.deployment.signing)
  * Docu (P/org.moflon.doc.workspace.configuration; OR: put it in GitHub wiki?)
  * PSFs (testing)


* MOSL-GT (feature)
  * MOSL-GT: XText language + XText-to-CF transformation
  * MOSL-GT UI: Editor etc.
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