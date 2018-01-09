This is a quick tutorial on how to setup MOSL-GT for beta testing

1. **Setup**: Install the following prerequisites in an **Eclipse Oxygen (2)**
   * eMoflon (2.32.0 or newer)
   * XText SDK
1. Open a fresh **Eclipse Oxygen 2** workspace
1. **Source code**: Import all projects (*master* branch)
   * https://github.com/eMoflon/emoflon-gt-ui-pattern
   * https://github.com/eMoflon/emoflon-gt-ui-controlflow
1. **XText code generation**: Run the following MWE2 workflows
   * /org.moflon.gt.mosl.controlflow.language/src/org/moflon/gt/mosl/controlflow/language/GenerateMOSLControlFlow.mwe2
   * /org.moflon.gt.mosl.pattern.language/src/org/moflon/gt/mosl/pattern/language/GenerateMOSLPattern.mwe2
1. **Runtime workspace**: Launch a fresh runtime workspace
   * Ignore the warning about the missing bundle *org.apache.xmlrpc*
   * A minimal example can be found in the *emoflon-examples* repository (branch: *master*)
   * Import the following projects
      * org.moflon.demo.mgt.doublelinkedlistmodel (Contains the static Ecore model)
      * org.moflon.demo.doublelinkedlist.mgt.operations (Contains the operation implementations in the MCT and MPT files)
       * Import XYZ