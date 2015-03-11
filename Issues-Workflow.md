1. Every change to the system must be associated with an issue in the GitHub system.
2. Every issue in the system must have an associated branch name ISSUE_\<issue number\> e.g. ISSUE_105
3. Small subtasks, with different issue numbers, can be grouped under a single feature branch. However, the feature must be it's own separate issue and linked to the subtasks with the syntax in the wiki link below. The branch name must use the number given to the feature issue.
4. Every commit message should be prepended by the branch name. Such as:

`ISSUE #105 - Changed variable name.`

Information on linking issues together via commit messages, and closing issues can be found on [GitHub Issues Wiki](https://guides.github.com/features/issues/)