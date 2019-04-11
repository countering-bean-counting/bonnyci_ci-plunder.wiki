## Data Sets

* TravisTorrent (part of http://2017.msrconf.org/#/challenge) - https://travistorrent.testroots.org/
* GHTorrent - http://ghtorrent.org/
* Github Archive - https://www.githubarchive.org/

## Papers/Articles

* "Oops, my tests broke the build: An analysis of Travis CI builds with GitHub" https://peerj.com/preprints/1984.pdf
  * Blog article summarizing ^^ research: https://blog.travis-ci.com/2016-07-28-what-we-learned-from-analyzing-2-million-travis-builds/
  * See additional articles here - https://testroots.org/publications.html
* A study that uses a similar data set to the one I'm pulling: http://cope.eecs.oregonstate.edu/papers/OpenSourceCIUsage.pdf
  * huge sample size and not much analysis beyond basic distributions (eg, box plots)
    * One way this study could be improved would be to break the projects up into groups and do more focused analysis there because I suspect there is a huge amount even within the "top 50 popular projects". 
  * Alternatively develop ratios or use models that better adjust for the likely large variation. Again, we don't know the actual variation in the population because they didn't provide it beyond language.
  * Conclusions drawn without proof of correlation
  * Concluding that PR's take less time to merge with CI.
    * Among the "most popular projects" evaluated, how many of those projects are community based projects and how many are simply private companies doing public work on Github? Are all of the contributors from the same company? In that case, pull requests would already take less time to be merged due to factors beyond the existence of CI.
    * If you want to measure how quickly PR's get merged as a metric dependent on CI, I would argue for a more balanced metric, like a ratio of pre-CI PR merge time vs post-CI PR merge time, per project.
    * They concluded that PR's merged faster by about 1 hour across all projects. I think this is the wrong statistic because velocity is very project dependent. If some projects do significantly more releases than others, it would skew the CI results. This metric needs to be adjusted for release velocity.
    * Projects that are less complex might need less review time for PR's. CI would not be the only factor affecting PR merge time in this case.
    * It wasn't clear when they considered the start time and if they considered reviews or comments in this number. Is it possible the pre-CI PR's took longer to merge because people felt the need to do more reviews and now they do less?
    * The way projects do their git workflow could skew these numbers. For instance, not all workflows merge PR's to master right away. They could merge PR's to a release branch and then merge the release branch to master. The CI was set up to automatically merge when the completed release branch PR passes. How many projects in the sample follow this pattern? How frequent are their releases? Either an adjustment needs to be made to account for workflow variation or group projects by workflow type and measure PR merge time there.
  * Interesting notion about debugging - the claim is the CI doesn't help with debugging. Should the CI help with debugging? How might it do that? Openstack for instance provides reproduce.sh. What does Travis provide? How valuable is that to CI users?
* Exploration of metrics that could be measured for capturing CI value: https://core.ac.uk/download/pdf/43558776.pdf
* Really well written paper from 2003 talking about the role of CI for two Open Source projects, Mozilla and FreeBSD - http://journal.acs.org.au/index.php/ajis/article/view/145/125
  * totally nails the open source angle of why CI is valuable particularly for open source projects
  * the suggestion here is it increases participation
* Thesis on measuring code quality - http://funnelfiasco.com/research/cotton_thesis_with_form30.pdf
  * Uses the SQALE tool to measure "technical debt" using a variety of factors
   * Note that this technical debt metric for us is not a literal value that we care about, but a comparable metric of overall code quality that can be compared across projects
   * I'm not sure what resources running this tool requires, it may be difficult to do for a large number of projects without sufficient computing resources
   * I'd want to see if it's possible to measure via historical snapshots. Github Archive goes back to 2012 and GHTorrent goes back to 2013.
  * Since the tool lists what metrics it considers in the calculation, I would want to manually review a sample of different projects to make sure the metric made sense
  * We also would need to check the correlation to see how much different factors influence this metric. So for instance if issue tracking across projects is inconsistent, then how much does issue tracking influence the calculation of the metric
* The SQALE Method - http://www.sqale.org/wp-content/uploads/2016/08/SQALE-Method-EN-V1-1.pdf
* Two very incomplete statements that make a lot of bold statements about CI but only used self-selected web survey respondents to prove their conclusions. Still some interesting ideas so worth reading.
  * https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2681906
  * https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2681909
* Initial and Eventual Software Quality Relating to Continuous Integration in GitHub
  * https://arxiv.org/abs/1606.00521
* Continuous integration in a social-coding world: Empirical evidence from GitHub
  * https://arxiv.org/abs/1512.01862 