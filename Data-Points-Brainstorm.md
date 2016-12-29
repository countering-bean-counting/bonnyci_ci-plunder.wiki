## Assumptions

Software development teams use CI in order to reduce errors in new code. CI reduces errors in new code by guaranteeing consistency in how new code is verified and by covering a broader scope of scenarios in less time than manual testing.

## Confounding Factors

Software development teams are made of people. Teams have different methods for development that may influence the rate of errors in releases beyond the existence of the CI. We should not make the mistake of assuming CI is the only factor influencing these results. Scientific methodology using control group data should be used before making strong conclusions about causation.

## Questions

### How do we measure the effectiveness of a CI system?
* How many errors were discovered as the result of a new merge to master that was then released?
* How do we identify releases for the projects? Tags, merges to master, milestones? How can we reliably determine this given the data available on Github?
* How do we identify errors?
  * How do projects track bugs?
  * How many new issues were created within a certain time span of a new release? How many of these issues explicitly reference the new release? Can we reliably correlate issues with releases?
  * How many releases were done closer together than is indicated by the usual time between releases?
* What was the frequency of errors in code releases prior to using the CI? This suggests we might want some non-CI using projects with similar statistics as a control group.

### How trustworthy is the CI system?
* How many false positives does the CI system report?
* How many false failures does the CI system report?
 * How often are failed jobs re-run with no changes resulting in a pass?

### How much is a CI system used?
* How many changes does the CI system test? What is the distribution by time intervals, by release intervals?
* How many hours does the CI system spend running tests?

### How available is the CI system?
* How often do outages occur?
* Correlation: How do outages affect usage?

### How do projects use their CI system?
* How complex is their config (eg, travis.yml)?
 * How many variables have they defined?
 * What are the similarities between projects?
 * What can we learn about outliers?
* How complex is their CI pipeline?
 * What are the verification stages prior to a release?
 * What combinations of tools are used? Why?

## BonnyCI Assumptions

BonnyCI has made some assumptions about existing CI systems available to Github users.

### Gating Limited to a Single Pull Request
They only allow for gating of commits contained in a single pull request.
They do not allow the gating of commits from different pull requests either within the same repo or another one.
* How many projects contain multiple, interdependent repos?
* How do projects currently test interdependencies?
* How important for projects is having this capability in their CI system?
 * Will this feature significantly decrease the errors in new code?

### No Automatic Merges
They do not automatically merge gated commits. They can be configured to do so but it's not easily available out of the box.

* How many projects have configured automatic merges?
* How do they compare to similar projects that do not use automatic merges?
 * See effectiveness measures above
* Do automatic merges decrease errors in released code?
* How much time does it typically take for someone to manually merge a commit when a job completed successfully?

### No Custom Environments
They provide vanilla environments that must be customized each time a job is run.

* How much customization do projects need in their test environments?
* How much time is spent in each job on setting up the environment prior to running tests?



