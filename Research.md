# Research

## Week 1 (01.03.2022 - 08.03.2022)

### 1. What is Git?

Git is a version management system, which is used for controlling and tracking code changes over time. Git is also free, open source and distributed. Distributed means that everyone has a copy of their development history. Git uses tree data structures and hashes under the hood to provide its functionality.

### 2. What is GitHub?

GitHub is currently most popular Git repository hosting platform. Hosting is done over Cloud.

### 3. Basic Git commands:

* `git init` initializes a new Git repository. The repository contains various versions of the project.

* `git add` adds a change made in the working directory to the staging area. 

* `git commit` is used to capture a snapshot of the staged changes in the staging area of a Git repository. 

* `git log` returns a history of commits made in the Git repository. The returned history contains information such as the SHA hash, author and date of the commit.

* `git checkout` command can be executed for both commits and branches. We can use this command to view and old commit or switch to another branch. 

* `git branch` lists all the branches in the project repository.

* `git merge` is used to integrate the forks made by a branch back together into a single branch. 

### 4. Git Branches & HEAD

A Git branch is a pointer to a commit in simple terms. The default branch of a Git repository is master and every time a commit is made, this pointer moves forward. 

We can create a new branch which represents an independent  line of development. Whenever we make commits on this new branch, the commits are recorded in the history of this branch, which can be accessed using the `git log` command, and commits on this branch result on a fork.

To keep track of the branch that we are on, Git uses the pointer called HEAD. Whenever we use the `git checkout` command, this pointer moves on to the latest commit on the branch we are on.

`git checkout` can be used to switch to a commit as well on a branch. If switch to a commit on a branch, the HEAD is said to become detached. 

### 5. How to get data out of Wikidata API?

The data stored on WikiData can be accessed through persistent URIs by appending the ID of the item on top of the URI 'http://www.wikidata.org/entity/{item-name}'. To access the data in a format of our choosing we can also extend the URL with an extension suffix that indicates the format of or item. Such as 'http://www.wikidata.org/entity/{item-name}.json'

Although accessing items through persistent URIs are useful, its use cases are limited. To perform complex queries and extract any kind of data, WikiData SPARQL endpoint can be used. For simple use cases, WikiData provides a GUI (https://query.wikidata.org) to perform queries, however for use cases related applications, the REST API endpoint can be used ( https://query.wikidata.org/bigdata/namespace/wdq/sparql?query={SPARQL}). More information on how to use this endpoint can be found in the following link (https://github.com/blazegraph/database/wiki/REST_API#query). 