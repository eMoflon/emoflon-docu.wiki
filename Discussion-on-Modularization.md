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