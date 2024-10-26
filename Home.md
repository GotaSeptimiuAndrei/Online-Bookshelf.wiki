# Welcome to the Page Turners wiki!

### Github Pull Requests 

Please follow and fill out the template of the PR.   
The title and description will be in the final Squash commit.

* Keep PRs as tiny as possible.
* Keep PRs focused on solving one problem only.
* Relevant title based on the conventional commits.
* Description of all important changes in the PR (clean and simple as commit messages).   
* Document In PR's body the details and add `!` on the PR title
* Open a PR with a descriptive title and summary of the changes. Include:
  1. Related issue numbers.
  2. A brief explanation of the feature or fix.
  3. Any additional notes for the reviewers (e.g., new dependencies, potential areas for testing).

### How to write a good Description and/or Git commit message
https://cbea.ms/git-commit/    
https://medium.com/swlh/writing-better-commit-messages-9b0b6ff60c67

### Branching
Since our project primarily uses the `main` branch, we create branches off `main` for each new feature, bug fix, or hotfix. Once complete, each branch will be merged back into `main` through a pull request. Following this simple branching strategy ensures that the codebase remains organized and easy to manage.

#### Branch Naming Convention
Format: Each branch name should follow the format: developer_name/#github_id-hyphenated_name

Examples:
* For a new login feature: `alex_jones/#11-login-feature`
* For fixing a signup bug: `maria_chen/#8-signup-bugfix`

#### Branch Types
* `Feature branches`: For developing new features or functionality.
* `Bugfix branches`: For fixing specific issues or bugs.
* `Hotfix branches`: For addressing critical issues that need an immediate fix in production.

#### Collaborating in Branches

If collaborating on an issue or task, there are two options:

- Work directly in the issue branch
- Create additional issue branches with PRs into the main issue branch.

### Reviewers
Reviewers fall into 2 categories:

- Mandatory - the PR should not be merged without this person or role's approval
- Informed - these reviewers are invited to comment but will not block the merge

**Mention the Mandatory reviewers in the PR message.**

#### Development Reviews

The author is responsible for deciding the mandatory reviewers as well as adding informed reviewers. The selection of mandatory reviewers should be proportional to the complexity and criticality of the change.

Consider the following guidance for reviewer selection:
- **Always require at least one reviewer** unless it is for an emergency fix for an already merged issue. For such emergencies, still invite reviewers for transparency and invite post-merge comments.
- Include one or more **Mandatory** reviewers on new feature implementations and bug fixes. Often **any dev** is a reasonable selection for Mandatory reviewers.

#### Reviewer process 
Both the author and the reviewers should consider the following before merging a PR:
* Does the code comply with your team’s coding standards?
* Is the code modular, logically structured and easy to read?
* Are variables and functions named suitably and meaningfully?
* Are functions, methods, behaviors, etc. sufficiently documented?
* Does the code work?
* How complex is the code and can it be simplified or is it “good enough”?
* Is there any duplicate or unnecessary code?
* How much of the code is covered with meaningful tests?
* Are there any “untested hot spots” that should be scrutinized in greater detail?
* Does the code cover all relevant failure states?
* Does the code meet performance requirements or have performance issues?
* Does the code meet security requirements or is it introducing any new possible security issues ? 

#### PR Comments

Resolve comments (don't merge with open comments). Reviewer or code author may resolve (preference for reviewer to close the loop where it doesn't delay the process).

Create issue and paste link if it is to be covered in another PR.

#### PR Iterations

Resolve comments

Notify reviewers when ready for review again

#### Merging PRs

Author-merge: Author is accountable for change and it's impacts.

If Reviewer merge, reviewer is assuming responsibility for the PR

