This page holds information how branches are created and used in development work. In the picture there is sketched out how to work with the branches to get better visualization. 

### main-branch
The "root" branch. Main-branch can be seen in many case as a production branch: this is the version of the program that is used in production.

### dev-branch
Dev-branch is used as a main branch in development. To dev-branch there is merged all new features, bug fixes and/or change request issues. After the time has passed, dev-branch will be merged to main-branch and production will get the new features and changes in to use. This is usually called "release" or "release package".

### feature-branch
Feature-branch is an upper level branch for some specific feature to be implemented. As a feature ticket is cut down to smaller tasks to be implemented, similar way feature-branch is cut down to smaller issue-branches. Feature-branch just collects all the implementations together and when all smaller issues are implemented, feature-branch can be merged to dev-branch. 

### issue-implementation-branch
For each issue there is created own branch similar way as e.g. feature is cut down to smaller tasks. It is a clear way of working when there is one branch holding only one ticket's changes. And because it is typical for only one developer to be assigned for a ticket, there will be avoided a lot of conflicts in code changes. After issue is fully implemented, issue-branch will be merged to feature-branch.

### bugfix-branch or maintenance-branch
*Note: these are missing from the picture*<br>
There can also be some development tasks that are not included e.g. in any feature, like bug fixes and general maintenance work. These branches are typically made from dev-branch and after implementation, these branches are merged to dev-branch. This is because this type of development work isn't a part of any larger whole, they can be straightly merged to the dev-branch.

![branches](https://github.com/user-attachments/assets/0f110a41-70ff-49aa-af2e-9eae16b9f16f)
