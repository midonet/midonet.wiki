All patches to MidoNet are submitted to [Gerrit](https://gerrit-review.googlesource.com/Documentation/), an open source, web-based code review system that enables a more centralized usage of Git.  The Gerrit code review system for MidoNet is publicly hosted on GerritHub.  Use this page to quickly set up your development environment so that it is hooked up to the Gerrit system.

## Setting up your account
Make sure to register your name and email to git:

```
$ git config --global user.name "FirstName LastName"
$ git config --global user.email "<your_email@youremail.com>"
```

Sign into [GerritHub](http://gerrithub.io) using your GitHub account. Set up your ssh-key in `Settings->SSH public keys`.

## Setting up your machine
Add a new remote for Gerrit:
```
$ git remote add gerrit ssh://your_gerrit_user@reviews.midonet.org:29418/midonet.git
```

Install git-review:

* OSX:
  ```
  $ sudo pip install git-review
  ```

* Ubuntu (12.04 or later):
  ```
  $ sudo apt-get install git-review
  ```

* RHEL / CentOS:
  ```
  $ yum install git-review
  ```

* Fedora:
  ```
  $ dnf install git-review
  ```

## Normal workflow
Make sure you have the last upstream changes:

```
$ git pull origin <target_branch>
```

Create a topic branch to do your work:

```
$ git checkout -b <branch_name>
```

Commit your changes after making sure that the unit tests pass:

```
$ git commit -a
$ git review <target_branch>
```
 
For the commit message, follow the rules below:

* The first line should be a brief summary of the patch, limited to 50 characters
* There should be a blank line after the first line
* Starting from the third line, provide a detailed description of the change.  Each line should not exceed 72 characters.
* Insert a blank line after the detailed description.
* Put 'Change-id', 'Fixes: #BUG_NUMBER' and 'Implements: #BLUEPRINT_NUMBER' at the bottom.


If the current branch is outdated Gerrit will warn you. Gerrit allows us to submit one review request per commit, if you have more than one commit, Gerrit will create one review request for each of them. Jenkins will run the tests as soon as you submit your review request. The result will be a -1/+1 Verified on the review request page.

Important: if you have to update your topic branch please try to avoid merge commits and use:
```
$ git pull --rebase origin <target_branch>
```

### Submitting a Draft

To submit a review for a draft (the code is not ready to be merged but you want comments):
```
$ git review -D
```

### Updating a change

To upload your change after addressing review comments:

```
$ git commit -a --amend
$ git review <target_branch>
```

## Review

Submitted code can be found in https://review.gerrithub.io/#/q/status:open.

The possible code review vote values are:
* -2: "Do not submit".  Any -2 blocks submit.
* -1: "I would prefer that you didn't submit this". Does not block submit.
* 0: No score
* +1: "Looks good to me, but someone else must approve."
* +2: "Looks good to me, approved
