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
