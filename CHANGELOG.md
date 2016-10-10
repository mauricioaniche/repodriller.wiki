# Changelog

## 2.6.0

* Bug fix when selecting commits per date
* GitRemoteRepository implemented
* Commit filters

## 2.5.0

* new blame() function that allows researchers to blame a file in a specific commit. It also allows the researcher to use between blaming the file _before_ or _after_ the current modificaiton
* new BetweenDates() commit range. Now researchers can pass a range of two dates and MM2 will only mine commits that happened within that range.

## 2.4.1

*   BUGFIX: getFileName() didn't work when modification=DELETE.

## 2.4.0

*   Commit has isMerge(), which identifies whether that commit is a merge.

## 2.3.0

*   Commit has getBranches(), which returns the list of branches that commit belongs to.

## 2.2.0

*   Modification has getAdded() and getRemoved(), which is the number of lines added and removed in that modification.

## 2.1.0

*   fromTheBeginning() option in DSL configuration.
*   Improvements in Git integration.

## 2.0.3

*   SVN support
*   .process() does not need a PersistenceMechanism anymore

## 2.0.2

*   Author and Committer in _Commit_ class (the _Committer_ class was renamed to _Developer_)

## 2.0.1

*   No more implementation of code metrics anymore. JDT and ANTLR parsers can still be used, but no implementation of CC, NOM, etc, is provided by the framework
*   New commits range: ListOfCommits, Range

## 2.0.0

*   First release ever! \o/