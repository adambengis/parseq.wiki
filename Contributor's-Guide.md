_All contributions must be made under the Apache License, Version 2.0._

## Committers

1. Master should always be left in a state where a new release can be made.

2. Create a descriptively named branch off of master.

3. Work on your feature on this branch, periodically pushing to github.

4. Verify that all tests pass.

5. Open a pull request for your branch to get it reviewed.

6. Once you get a :+1:, :shipit:, or the like from another committer, change to master, use `git merge --ff-only <feature-branch>` and then push your changes to the github repo.

7. Cleanup the github repo by removing the branch using `git push :<feature-branch>`

## Non-Committers

_Note: if you intend to make large changes, please let us know by [filing an issue](https://github.com/linkedin/parseq/issues)._

1. Fork the ParSeq repository on github.

2. Make changes in your fork.

3. Verify all tests pass.

4. Initiate a pull request.

5. One of the ParSeq committers will review your request and either provide feedback or pull the commit into the master repository.

# Resources

* [[Getting ParSeq]] - in particular, see the section for building ParSeq from source

* [Issue Tracking](https://github.com/linkedin/parseq/issues)

* [Continuous Integration](http://travis-ci.org/linkedin/parseq)