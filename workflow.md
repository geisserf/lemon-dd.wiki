# Development workflow
We use the [issue-tracker](https://gkigit.informatik.uni-freiburg.de/bwright/Numeric-Catamorphism/issues) to discuss all plans, changes and progress.

If you are about to develop some enhancement or fix some bug, you should stick to the following workflow:

1. If there is no issue in the issue-tracker for your bug or feature, open one.
2. Update to the latest version of the master branch.
3. Create a new branch. If the issue you are working on is **issue #x** in the issue tracker, name the branch **issue-x**. Please make sure that the name is (really!) the word "issue, followed by a minus sign, followed by the number. Assuming you work on issue 42, the following command creates the correct branch: ``` $ git checkout -b issue-42 ```
4. Resolve the issue in the branch. If there are open questions, discuss them in the issue tracker.
5. Always make sure that your changes are compatible with the [coding style](coding_conventions).
6. Always make sure that your code is covered by [unit tests](unit_tests).
7. If you would like to share your code (because the issue is resolved or for some intermediate discussion), push your changes to the repository (in your issue branch).
8. If you would like to have someone look at your code _even though the issue isn't fixed yet_, find a reviewer who agrees to review your code and use a pull request to discuss the current state of the work. The pull request is declined at the end of the discussion.
9. Find a reviewer for the final review and submit a pull request. 
10. Discuss the implementation with that reviewer and make final adaptions based on the discussion. If anything important comes up during discussion, make sure to add a note in the issue tracker as the pull request discussion will not be archived.
11. When the developer and the reviewer agree that the issue is resolved, the reviewer closes the pull request by merging the code into the master branch. Please make sure that the issue branch is closed (this is a gitlab option).
12. The reviewer closes the issue in the issue tracker and adds a link to the hash of the merge commit.