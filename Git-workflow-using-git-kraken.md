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
* Branch naming convention:
Branch's name should start with _`feature/`_ followed by a name describing the new feature using camel case to separate each words.  

Feature branches (or sometimes called topic branches) are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

Feature branches typically exist in developer repos only, not in origin.
