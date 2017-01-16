## Assumptions

* Software development teams use CI in order to ~~reduce released code errors~~ improve code quality by guaranteeing consistency in how new code is verified and by covering a broader scope of scenarios in less time than manual testing.
* Software development teams use CI in order (TBD: build trust? ensure platform/production stability?) by releasing new code quickly.
* Software development teams use CI in order to increase community participation by (TBD: ??).

Updates:

* Reducing errors is only one small part. Improving code quality is more accurate.
* Reducing code errors or improving code quality may not the primary reason why CI is valuable to development teams, although it may be the perceived primary reason. 
* For community-driven open source projects, CI is valuable because it increases participation

## Confounding Factors

Software development teams are made of people. Teams have different methods for development that may influence the rate of errors in releases beyond the existence of the CI. We should not make the mistake of assuming CI is the only factor influencing these results. Scientific methodology using control group data should be used before making strong conclusions about causation.

## Questions

### How do we measure the effectiveness of a CI system?
* We can measure effectiveness by determining how CI use affects code quality using the SQALE method to measure code quality.
 * Null Hypothesis: CI doesn't impact code quality
 * Hypothesis 2: The code quality measurement we generate isn't useful or accurate due to shortcomings in our data.
 * How does the measure of code quality change over time? Before CI use and after CI use?
 * How does the measure of code quality compare between projects that use CI and ones that don't?
* We can measure effectiveness by determining the number of errors associated with releases.
  * Null Hypothesis: CI doesn't actually decrease the number of errors in releases (there is no correlation between number of errors and CI usage).
  * Hypothesis 2: We cannot reliably measure errors.
  * Hypothesis 3: Because error tracking varies too much across projects, measuring errors for a large sample is a project in its own right (and beyond the scope of our research)
  * How many errors were discovered as the result of a new merge to master that was then released?
  * How do we identify releases for the projects? Tags, merges to master, milestones? How can we reliably determine this given the data available on Github?
  * How do we identify errors?
  * How do projects track bugs?
  * How many new issues were created within a certain time span of a new release? How many of these issues explicitly reference the new release? Can we reliably correlate issues with releases?
  * How many releases were done closer together than is indicated by the usual time between releases?
    * frequency of bug-fix releases within some adjusted time frame (eg a week depending on the usual release pattern) of the previous release
  * What was the frequency of errors in code releases prior to using the CI? This suggests we might want some non-CI using projects with similar statistics as a control group.
  * Can we measure errors in code with our data? We can use predictive modeling to test this. Given the data we have, can we predict the number of new issues that will be created after a new release?
    * If we cannot predict this, we don't have the right data. Therefore we cannot use errors as a metric to measure effectiveness.
    * If we can predict this, we haven't proved that CI is the cause. All this says is that our data very likely can measure this. We would need to decide how far down this rabbit hole we want to go and determine next steps at that point.
* How do we measure participation?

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

### How does CI affect projects?
* For established projects that did not use CI previously, what changed when they introduced it?
* What factors outside of the Github data could account for those changes?

### What types of projects do we want to target?
* Minimum number of contributors to project
* Minimum age of project; Minimum number of releases
* License
* Use TravisCI or don't use any CI
* Language?
* org vs user?
* Fork status?

## BonnyCI Assumptions

BonnyCI has made some assumptions about existing CI systems available to Github users.

### Gating Limited to a Single Pull Request
They only allow for gating of commits contained in a single pull request.
They do not allow the gating of commits from different pull requests either within the same repo or another one.
* How many projects contain multiple, interdependent repos?
* How do projects currently test interdependencies?
* How important for projects is having this capability in their CI system?
 * How does this feature correlate to our "value" metrics?

### No Automatic Merges
They do not automatically merge gated commits. They can be configured to do so but it's not easily available out of the box.

* How many projects have configured automatic merges?
* How do they compare to similar projects that do not use automatic merges?
* How does this feature correlate to our "value" metrics?
* Do automatic merges decrease errors in released code?
* How much time does it typically take for someone to manually merge a commit when a job completed successfully?
* How do projects organize access rights for merges? Do they use teams? 
 * Zuul filters reviews through membership to certain team (eg core), how much extra effort would it require for teams to follow this workflow?
 * Can you block merges for everyone except the CI? Does anyone do this?

### No Custom Environments
They provide vanilla environments that must be customized each time a job is run.

* How much customization do projects need in their test environments?
* How much time is spent in each job on setting up the environment prior to running tests?
* How does this feature correlate to our "value" metrics?

### Who is our target audience?
We have not defined our target audience. To identify this audience, we need to determine what projects value CI in the ways BonnyCI provides value. The questions listed under the assumptions stated above attempt to address those data points.

* How does our target audience fit with other CI efforts? Are we potentially targeting the same audience or a different audience? As a result of our research do we have insights on their target audience that would be useful to them?
* What projects currently use bors/homu? Why do they use it?
 * http://homu.io/
 * https://github.com/graydon/bors

### Non-Openstack Projects using Openstack Infra tools
Are there any non-Openstack projects that currently use Zuul or other Infra tools? To predict the value of BonnyCI, we should evaluate non-Openstack projects that have set up a pipeline with the same tools used by Openstack Infra.

* wikimedia
* opnfv (might use some parts?)
