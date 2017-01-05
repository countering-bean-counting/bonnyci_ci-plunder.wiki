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
   * one way this study could be improved would be to break the projects up into groups and do analaysis there. Alternatively develop ratios or use models that better adjust for the likely large variation (again they didn't provide a demographic breakdown just box plots).
 * no demographic breakdowns beyond language used
 * interesting notion about debugging - the claim is the CI doesn't help with debugging. Should the Ci help with debugging? How might it do that? Openstack for instance provides reproduce.sh. What does Travis provide?
* Exploration of metrics that could be measured for capturing CI value: https://core.ac.uk/download/pdf/43558776.pdf