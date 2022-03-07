# Research

## Week 1 (01.03.2022 - 08.03.2022)

### 1. What is Git?

Git is a version management system, which is used for controlling and tracking code changes over time. Git is also free, open source and distributed. Distributed means that everyone has a copy of their development history.

### 2. What is GitHub?

GitHub is currently most popular Git repository hosting platform. Hosting is done over Cloud.

### 3. Basic Git commands:

* `git init` initializes a new Git repository. The repository contains various versions of the project.

* `git add` adds a change made in the working directory to the staging area. 

* `git commit` is used to capture a snapshot of the staged changes in the staging area of a Git repository. 

* `git log` returns a history of commits made in the Git repository. The returned history contains information such as the SHA hash, author and date of the commit.

* `git checkout` command can be executed for both commits and branches. We can use this command to view and old commit or switch to another branch. 

* `git branch` lists all the branches in the project repository.

### 4. Git Branches

& Git branches are effectively a pointer to a snapshot of your changes

### 5. How to get data out of Wikidata API?

The data stored on WikiData can be accessed through persistent URIs by appending the ID of the item on top of the URI 'http://www.wikidata.org/entity/{item-name}'. To access the data in a format of our choosing we can also extend the URL with an extension suffix that indicates the format of or item. Such as 'http://www.wikidata.org/entity/{item-name}.json'

Although accessing items through persistent URIs are useful, its use cases are limited. To perform complex queries for items, MediaWiki API can be used. The detailed MediaWiki API (https://www.wikidata.org/w/api.php) can be used to make a query of our choosing. To even ease our burden we can also use the MediaWiki API sandbox to build the queries for us (https://en.wikipedia.org/wiki/Special:ApiSandbox).