
Please note that we follow the GitFlow branching model: http://nvie.com/posts/a-successful-git-branching-model/

# Basic Git Workflow

## Cloning the repository

1. Clone the repository from the Gerrit server: 

````
git clone "https://review.gerrithub.io/SiLeBAT/mibi-portal-client" && (cd "mibi-portal-client" && mkdir -p .git/hooks && curl -Lo `git rev-parse --git-dir`/hooks/commit-msg https://review.gerrithub.io/tools/hooks/commit-msg; chmod +x `git rev-parse --git-dir`/hooks/commit-msg)`
````
## Day to day work

This workflow is default workflow, applicable when one developer with Repository access works on a ticket detailing a user story. As we use Gerrit as a CR tool, we follow the standard Gerrit workflow.  Please see an example here: https://review.gerrithub.io/Documentation/intro-gerrit-walkthrough.html

1. Make sure all your local branches are up-to-date (especially develop):

`(on develop)$ git pull`

2. Create a new feature branch off the develop branch, using the following branch name structure: feature/[ticketnumber] e.g.

`(on develop)$ git checkout -b feature/123 develop`


3. Code & commit away happily on your local feature branch. Commits could be done e.g. via
````
(on feature branch)$ git add .
(on feature branch)$ git status
(on feature branch)$ git commit
````

4. When you're convinced that your feature is working, all the conditions of satisfaction and the definition of done are met: Squash all your commits on your feature branch (e.g. using interactive rebase or soft reset). Please make sure that your commit messages are appropriate and well formatted (here are some good guidelines: https://chris.beams.io/posts/git-commit/).  Most important is the inclusion of the ticket number in the Git commit message body under the "Ticket" key. For example for the ticket number #0 from the mibi-portal-client repository (each Ticket is linked to a repository), the Git commit message would look something like this:
````
Initial commit

This is the initial commit

Ticket: SiLeBAT/mibi-portal-client#0
````
You need to specify the `SiLeBAT/mibi-portal-client`-prefix only if the you are committing to another repository.

You also can you multiple references. If you are going to commit e.g. something to mibi-portal-server and you want to reference the above ticket and the ticket #5 from mibi-portal-server you can use:

`Ticket: #5 SiLeBAT/mibi-portal-client#0`

Please note: A ticket reference may not be preceeded by an non space character.

5. Checkout develop, make sure it's up-to-date.
````
(on feature branch)$ git checkout develop
(on develop)$ git pull
````
6. Rebase the feature branch.  Fix merge commits if necessary.

````
(on develop)$ git checkout feature/123
(on feature branch)$ git rebase develop
````

7. Test the feature on the developer machine & if working push your accepted changes to the develop branch, set a Reviewer via the GerritHub Web interface & wait for the review

`(on feature branch)$ git push origin HEAD:refs/for/develop`

N.B. For a great introduction on how to conduct a code review, see https://mtlynch.io/human-code-reviews-1/

8. If additional changes are required after the review, integrate these with 
`git commit --amend`
and push again
`$ git push origin HEAD:refs/for/develop`

9. When the CR returns a +2, submit the Pull request using the GerritHub interface (https://review.gerrithub.io).  GerritHub will forward the change to GitHub.

10. Finally pull the changes into develop to make sure it's up to date & delete the feature branch

`````
(on feature branch)$ git checkout develop
(on develop)$ git pull
(on develop)$ git branch -d feature/123
`````

### TODO
1. External developer workflow
2. Workflow for multiple developers on same feature branch 


