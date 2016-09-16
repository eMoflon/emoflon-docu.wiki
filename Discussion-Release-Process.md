At some point in the future, the whole deployment process needs to be restructured because we currently are not able to host multiple versions of eMoflon on **one** update site.

Necessary steps are:
 1. Assign meaningful version numbers when building a release/beta/patch (cf. https://github.com/eMoflon/emoflon-issue-tracking-system/issues/348, semver.org)
 2. The deployment process needs to know its target update site in order to update all relevant artifacts.
   * This would be a major drawback in comparison to now: Currently, we may test eMoflon locally and deploy afterwards. If we were to tie a certain deployed version to a fixed location, things would become more complicated.
   *  **RK**: Or is it possible to "merge" two update sites?  **VG**: Yes. One can either update these two jar files to include different versions of the same features/plugins, or one can build a hierarchical update site structure. (An update site is basically a set of features and plugins plus these two jar files.)