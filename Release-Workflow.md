# MidoNet dev and release workflow
This page describes the branching model that structures MidoNet's dev and release cycles.

## Responsibilities
Component maintainers are responsible for the health of their packages at all phases of the release cycle.

## Branches and packages

### midonet project

Sample package names are provided below, for both RHEL and DEB. Timestamps are in UTC time-zone, in the format YYYYMMDDhhmm as outputted by `date -u +%Y%m%d%H%M`. These are the different types of branches in the repository, along with their standards and meaning.

Please note that the package name standards are bound to change in the near future.

**Development**: contains new features and bug fixes in active development. Devs work mainly here and are responsible to set the `fixVersion` field in JIRA according to the version currently committed here.

* Naming Scheme: `master`
* Version in source: `vX.Y-SNAPSHOT`
* Package:
  * Debian: `<component<_X.Y~<timestamp>_all.deb`
  * RHEL6: `<component>-X.Y-0.0.<timestamp>.el6.noarch.rpm`
  * RHEL7: `<component>-X.Y-0.0.<timestamp>.el7.noarch.rpm`
  * Note that the .el6 / .el7 distinction is only required for components whose RHEL6 and RHEL7 packages differ.
* Target repository: `unstable`

**Staging**: created after a "feature freeze" it contains sufficient features required for a given version. This code will be QA'd and stabilised with bug fixes until it's approved for release. After releasing, the branch is considered **maintenance** and must only receive bug fixes explicitly requested by Product through the fixVersion field of JIRA issues. At any point Product may request to release a new **patch** version vX.Y.(Z+1) containing the new bug fixes added. NO NEW FEATURES are allowed in a staging/* branch.

* Naming scheme: `staging/vX.Y`
  * **Must** be branched off master
  * RCs will be tagged on this branch as  `vX.Y.Z-rcN` (N starting at 0, ++ on every new RC)
* Version in source: `vX.Y-SNAPSHOT`
* Packages:
  * Debian: `<component>_X.Y~<timestamp>_all.deb`
  * RHEL6: `<component>-X.Y-0.0.<timestamp>.el6.noarch.rpm`
  * RHEL7: `<component>-X.Y-0.0.<timestamp>.el7.noarch.rpm`
    * Note that the .el6 / .el7 distinction is only required for components whose RHEL6 and RHEL7 packages
  * Target repository: `testing`

**Releases**: Code has successfully passed the QA phase and released. After a release is complete, the stable/vX.Y.Z branch is closed and will not receive any new commits.

* Naming scheme: `stable/vX.Y.Z`
  * **Must** be branched off staging/vX.Y after desired bug fixes are merged.
* Version in source: `vX.Y.Z`
* Packages:
  * Debian: `<component>_X.Y.Z-1.0_all.deb`
  * RHEL6: `<component>-1.7.0-1.0.el6.noarch.rpm`
  * RHEL7: `<component>-1.7.0-1.0.el7.noarch.rpm`
    * Note that the .el6 / .el7 distinction is only required for components whose RHEL6 and RHEL7 packages
  * Target repository: `stable`

**Hotfixes**: meant to address a mission-critical issue found found in a released version without waiting for a patch release that would require a full QA cycle. For this purpose, we use a new branch off the corresponding stable/<version> branch. This allows maintaining the original released version untouched, while being able to provide custom hotfixes for different users. Hotfixes are custom-built and, as releases, remain closed after released. Hotfixes must be backported into relevant maintenance branches for their inclusion in ordinary patch releases.

* Naming scheme: `hotfix/vX.Y.Z.<id>`
  * **Must** be branched off `stable/vX.Y.Z`
* Version in source: `vX.Y.Z.<id>`
* Packages:
  * Debian: `midonet-api_X.Y.Z.hf1-0.0_all.deb`
  * RHEL: `midolman-1.7.0.hf1-0.0.noarch.rpm`
* Target repository: `stable`

### python-midonetclient project

**Branch model**: Currently we have only one branch "master" that will be compatible with multiple versions of MidoNet API, which is in `midonet` repository.


**Releases**: We have a single line of version that conforms to [[http://semver.org/|Semantic Versioning 2.0.0]], starting from 1.8.0. RC and official releases are tagged in git repository with vX.Y.Z-rcN and vX.Y.Z accordingly, from which packages are produced.

**Version String in Packages**
  * Unstable releases:
    * `X.Y.Z-rc[lastRC].[numberOfCommitsFromLastRC].g[gitShortHash]`
  * RC releases
    * `X.Y.Z-rc[rcReleaseNumber]`
  * Official releases
    * `X.Y.Z`

### python-neutron-plugin-midonet project

**Branch model**: The branch model of python-neutron-plugin-midonet conforms to OpenStack's [branch model](https://wiki.openstack.org/wiki/Branch_Model). Note that we maintain "master" and "stable/*" branches that should be compatible with OpenStack, and we do not usually sync tags with tags found in OpenStack repositories.

**Releases**: We have a format "UpstreamOpenStackVersion"-"MidoNetPluginVersion" for the release name. UpstreamOpenStackVersion is for [OpenStack release](https://wiki.openstack.org/wiki/Release_Naming) that is compatible with the MidoNet plugin. MidoNetPluginVersion is Major.Minor sequential numbered version starting from 1.0. For example, our first release of the plugin that is compatible with OpenStack Juno will be 2014.2-1.0.

**Version String in Packages**
  * Unstable releases:
    * `YYYY.N-Major.Monor-rc[lastRC].[numberOfCommitsFromLastRC].g[gitShortHash]`
  * RC releases
    * `YYYY.N-Major.Monor-rc[rcReleaseNumber]`
  * Official releases
    * `YYYY.N-Major.Monor`

## Visual representation of the development & release cycle for "midonet" project
**NOTE: this graph is out of date, we'll be fixing it soon. The releases and hotfixes are made in BRANCHES, not TAGs.**

![MidoNet Release and Dev Cycle](https://raw.githubusercontent.com/wiki/midonet/midonet/images/ReleaseAndDevCycle.png)

* Red = bugfix
* Green = change to version number committed in repo
* Yellow = feature freeze point
* Red-on-yellow = hotfix
* Bold = branch
* Italics = tag

## Release instructions per phase
### Development
* Developers push code to Gerrit, which eventually gets merged into `master`
* Jenkins:
  * Gate jobs: Unit, MDTS, Tempest, running on Gerrit patches for `master`, full pass required to merge.
  * Nightly jobs: Unit, MDTS, Tempest tests on the upstream `master` branch, and produce `unstable` packages that are uploaded to the signing proxy and then published into our Debian and RHEL repos.
  * **TODO**: MDTS should only on packages (so that we test the packages themselves, early). This is not the case yet, but should be configured.

### Feature freeze new branch staging/vX.Y
* Creation:
  * The developers responsible for merging the last patches required for the feature freeze (or the Project Manager) notify the release manager with the git SHA corresponding to the last commit required.
  * The new branch "staging/vX.Y" is cut off the given SHA ("feature freeze" point).
  * Push the staging/vX.Y branch to Gerrit and Github
   * Note that the X.Y-SNAPSHOT should be already committed in source.
  * Bump version in master branch to vX.W, where W = Y+1:
   * Open `build.gradle` and change the version number.
   * Commit, submit the review, verify that the code compiles, and merge it.
* Jenkins:
  * Same configuration as a development branch, but based on the new staging/vX.Y branch.
* Notify the development mailing list that:
  * All bugfixes needed on vX.Y must go to staging/vX.Y (and master, of course).
  * Devs must **not** commit new features to staging/vX.Y
* JIRA
  * Add MidoNet versions for the following versions:
   * `vX.W.0` (the new version under development in master)
   * Assuming the new staging branch is targeting `vX.Y.Z`, create a version `vX.Y.(Z+1)` for bugs that won't hit the `vX.Y.Z`
  * Update the filter for `vX.Y` bugs board to include `vX.Y.(Z+1)`
  * Create the `vX.Y` bugs board and corresponding filter to include `vX.Y.Z`

### Stabilisation: bug fixes into staging/vX.Y and RCs produced
* The developer that merges the last bugfix required for the next RC into the `staging/vX.Y` branch should notify the release manager with the SHA.
  * Note that for rc0, the SHA will typically correspond do the "feature freeze point" above.
* The release manager will tag the new RC as `staging/vX.Y.Z-rcN`, and push it to GitHub, use:
  * `git checkout <SHA>`
  * `git tag -a vX.Y.Z-rcN`
  * `git push origin vX.Y.Z-rcN`
* Deliver packages to the signing box using the Jenkins [on-demand jobs](http://dev-jenkins.midokura.com:8080/view/packaging/)  for each distro. These jobs allow a "Build with Parameters" that will require:
  * Git revision: use the SHA that you tagged (TODO: automate this, it wasn't working in the old Jenkins version but this problem should be gone now)
  * Publish checkbox: mark it to have packages sent to the signing machine, otherwise they will remain stored temporarily in the Jenkins instance.
  * Modify the job description with details about the packages.
  * **TODO: automate picking up new tags and building**

### Final release
* Provide a SHA to the release manager. This SHA will typically be the one of the last RC (which QA approved), or one with some minor bugfix.
* Checkout said SHA **in a new branch**, called `stable/vX.Y.Z`
* Update versions on the new branch to the final release version:
  * Gradle: edit `build.gradle`, search for `midonetVersion` and replace to `X.Y.Z`
* Commit this change, and push the branch directly to GitHub:
  * typically: `git push origin stable/vX.Y.Z`
  * Note that this commit does **not** go into `staging/vX.Y`
* Deliver packages to the signing box.
  * Again, trigger the on-demand Jenkins jobs for DEB, RHE, RHEL7

### Hotfix
These are similar to releases, they involve creating a new branch off the corresponding stable/vX.Y.Z, applying a commit and modifying the version with a hotfix specific version. Mostly:

`git checkout -b hotfix/v1.5.0-<id> stable/v1.5.0 # assuming we hotfix v1.5.0 here  # make your changes  # modify the version in the build files to 1.5.0-<id>  # commit  git push hotfix/v1.5.0-<id>`

<id> should be replaced with a unique identifier for the hotfix.

This hotfix should go through ordinary CI, but can be done with an ad hoc job that tests the specific revision. The bugfix should later be committed to master and other maintenance branches following the ordinary bugfixing process.

## Packaging

This section explains how to produce packages from the source tree. For naming standards, please refer to the [[branches and packages]] section.

### How to package Midolman and Midonet API
* Debian: `gradle clean debian -x test`
* RHEL6: `gradle clean rpm -x test`
* RHEL7: `gradle clean rpm -PrhelTarget=7 -x test`

### How to package python-midonetclient

`./package.sh` produces both RPM and debian packages.


### How to package python-neutron-plugin-midonet
`./package.sh` produces both RPM and debian packages.
