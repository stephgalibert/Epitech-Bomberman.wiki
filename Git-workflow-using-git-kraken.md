# Workflow

## Summary
The Feature Branch Workflow still uses a central repository, and master still represents the official project history. But, instead of committing directly on their local master branch, developers create a new branch every time they start work on a new feature. Feature branches should respect the naming convention described further in this document. The idea is to give a clear, highly-focused purpose to each branch.


## The main branches

The central repo holds two main branches with an infinite lifetime:
* master
* develop

We consider **origin/master** to be the main branch where the source code of HEAD always reflects a **production-ready state**. 
 
We consider **origin/develop** to be the main branch where the source code of HEAD always reflects a state with the **latest delivered development changes** for the next release. Some would call this the “integration branch”.  

When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into master somehow and then tagged with a release number. How this is done in detail will be discussed further on.

## Supporting branches
Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:

* Feature branches
* Release branches
* Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets.

#### Feature branches 
* May branch off from:  `develop`  
* Must merge back into: `develop`  
* Branch's name should start with _`feature/`_ followed by a name describing the new feature using underscore to separate each words. The complete name must be under 25 characters.  

Feature branches are used to develop new features for the upcoming or a distant future release. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

***
**At least 2 project's participants have to validate the pull request before merging.**  
**Once the request has been validated, anyone who work on the feature is allowed to merge**
***

#### Release branches 
* May branch off from: `develop`
* Must merge back into: `develop` and `master`
* Branch's name should start with _`realease/`_ followed by the version number.

Release branches support preparation of a new production release. They allow for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.). By doing all of this work on a release branch, the develop branch is cleared to receive features for the next big release.

The key moment to branch off a new release branch from develop is when develop reflects the desired state of the new release. 

It is exactly at the start of a release branch that the upcoming release gets assigned a version number. Up until that moment, the develop branch reflected changes for the “next release”, but it is unclear whether that “next release” will eventually become 0.3 or 1.0, until the release branch is started. That decision is made on the start of the release branch and is carried out by the project’s rules on version number bumping.

***
**The only person allowed to create and merge a release branch are [Stephane Galibert](https://github.com/Stephouuu) and [Sébastien Saletes](https://github.com/seb-saletes)**
***

#### Hotfix branches 
* May branch off from: `master`
* Must merge back into: `develop `and `master`
* Branch's name should start with _`hotfix/`_ followed by a name describing the new feature using underscore to separate each words. The complete name must be under 25 characters.  

Hotfix branches arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

****
**The only person allowed to create and merge an hotfix branch are [Stephane Galibert](https://github.com/Stephouuu) and [Sébastien Saletes](https://github.com/seb-saletes)**
****


## Using GitKraken

#### Create a Branch
1. Select the branch that you want to diverge from
2. Click on the option and select `create a branch`
3. Enter the branch name following the convention listed above
4. Press `enter `to validate

![Create branch procedure](http://pichoster.net/images/2016/05/19/pjimageyiAmR.jpg)  

#### Submit a pull request
1. Push your feature branch on the remote
2. Click on `Create Pull Request`
3. Select the corresponding branches. Use a valid title and description and click on `Create Pull Request`

![Create branch procedure](http://pichoster.net/images/2016/05/19/request.jpg)

#### Rebase
 Rebasing unifies the lines of development by re-writing changes from the source branch. It simplifies history and it is the most intuitive and clutter-free way to combine commits from multiple developers in a shared branch.

Since interactive rebase is not yet supported by GitKraken, the developer in charge to merge must rewrite all his commit and create an unique commit describing the whole feature.
The commit message must be in according to this [convention](http://chris.beams.io/posts/git-commit/)

1. Reset the branch since the initial commit (soft reset)
2. Make a new commit with complete title and description
3. Force push the new commit
4. Drag and drop the new branch to the desired location and select the rebase option

![Rebase procedure](http://pichoster.net/images/2016/05/19/rebaseJoin.jpg)


