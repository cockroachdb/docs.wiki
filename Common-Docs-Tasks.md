This page contains suggested steps for common docs workflows. It is intended for CockroachDB writers.

## Write Workflow

When you're starting on a new docs project:

1. Switch to `gh-pages`, if you're not already there: `git checkout gh-pages`.
2. Create a new branch: `git checkout -b "<your branch name>"`.
3. Write.
4. See the files you've modified: `git status`.
5. Stage files for commit: `git add .` (stage all modified files) or `git add <filename>` (stage specific file).
6. Commit changes: `git commit -m "good message describing changes"`.

## Review Workflow

Once you're ready to have work reviewed:

1. Push local branch to server (first time): `git push -u origin <branch name>`.
2. In UI, create a pull request with a brief description, and assign a reviewer.
3. Edit local branch based on feedback.
4. Push edits to the server: `git push`.
5. Once you get LGTM from the reviewer, merge the PR and delete the remote branch.
6. Switch to `gh-pages`: `git checkout gh-pages`.
7. Update `gh-pages`: `git pull`.
8. Delete the local PR branch: `git branch -d <branch name>`.

## Publish Workflow

Once you've merged your changes with `gh-pages`, use TeamCity to push a new version to [cockroachlabs.com/docs](https://cockroachlabs.com/docs):

1. Go to [teamcity.cockroachdb.com](https://teamcity.cockroachdb.com).
2. Under **Internal > Docs > Test Docs**, click **Run**. TeamCity will run `gh-pages` through Jekyll and sync the output to the `\testdocs` directory on dreamhost. 
3. Go to 3. [cockroachlabs.com/testdocs](https://cockroachlabs.com/testdocs) and make sure all's well.
4. Back in TeamCity, under **Internal > Docs > Production Docs**, click **Run**. TeamCity will run `gh-pages` through Jekyll and sync the output to the `\docs` directory on dreamhost. 
3. Go to [cockroachlabs.com/docs](https://cockroachlabs.com/docs) and make sure all's well.

## Release Notes Workflow

## Other Tasks

### Squash Commits

### Remove Commits

### Regenerate SQL Diagrams and Function Docs
1. Get on your PR branch: `git checkout <branch name>`.
2. Run: `make`. 

### Change a SQL Diagram