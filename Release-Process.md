This page explains the release cycle for all the projects.

## MidoNet

MidoNet release cycle can be described in the following stages:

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
* The release manager will tag the new RC as `staging/vX.Y.Z-rcN`, and push it to GitHub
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

\<id\> should be replaced with a unique identifier for the hotfix.

This hotfix should go through ordinary CI, but can be done with an ad hoc job that tests the specific revision. The bugfix should later be committed to master and other maintenance branches following the ordinary bugfixing process.


## MidoNet Client

TODO (this may become the same as MidoNet)


## Neutron MidoNet Plugin

The release cycle of the plugin follows closely the [release cycle of OpenStack](https://wiki.openstack.org/wiki/Release_Cycle).  The versioning and the branching model are explained [[here|Branching Model]].   

Note that for each OpenStack cycle there would be work done directly in upstream.  For that, we just follow the regular release process of OpenStack.

The release cycle of the plugin is broken up into the following:

### Planning

At the beginning of each OpenStack release cycle, the features that need to be implemented for the release is discussed and documented.  Planning is continuous but it is the first thing that happens at each cycle.  

### Development

Development process follows that of MidoNet, where the developers submit code to !GerritHub for review, and gets merged upon acceptance. 

### Code Freeze

Code freeze happens the same time as the upstream code freeze, typically a month before the release.

TODO: this may change

### Release

The downstream plugin is released when the upstream OpenStack is released. 
