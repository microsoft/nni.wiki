For contributing source code to the project smoothly, every contributor should follow the below guidance.

![](https://user-images.githubusercontent.com/22703054/45674960-bd2e9000-bb60-11e8-89e3-d824a438b656.png)

### Branch

* **Release candidate branch**

Use master branch as release candidate branch, only feature/bug fix which fully passed test can commit to this branch.

* **Stabilizing branch**

For each release version, the release manager will create a corresponding branch and start integrate test on that branch. Only bug fix pull request is acceptable for this branch. The release manager is also responsible for regularly merge back the issue fixing commits back to the release candidate branch.

* **Stabilized branch**

For each released version, keep the corresponding branch. Usually they won't be updated again, except for critical problems.

* **Developing branch**

For feature developing or bug fixing, should create specific branch by contributors themselves name as dev_`feature name` or dev_`issue id`, and complete and fully pass test before submit pull request.

### Pull Request
* Each Pull Request must be associated with an issue.
* The target of every pull request should always be the master branch (release candidate) at first, and the release manager will determine and assign a specific target for the pull request. 
* The release manager will determine which time is suitable for releasing a new version, and he/she will create a new stabilizing branch base on the release candidate branch, and start integrate test for stabilizing. The release manager is also responsible for merging the issue fixing commits back to the release candidate branch. 

### Release version
* Each release version should has a corresponding tag (e.g. v0.10, v0.11), the tag should not be modified in principle.
* For small update or urgent bug fix, slightly increase the version number, for import feature, significantly increase the version number.