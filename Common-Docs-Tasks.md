This page provides instructions for common docs tasks. It's intended for internal CockroachDB contributors working from branches in the docs repo rather than from external forks. 

**Note:** With `git`, there are many ways to reach the same outcome. The `git` steps here are based on Jesse's current workflow. If there's a better/more efficient way to do something, please let him know. 

- [Start Writing](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#start-writing)
- [Get Reviewed](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#get-reviewed)
- [Publish](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#publish)
- [Release Notes](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#release-notes)
- [Squash Commits](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#squash-commits)
- [Remove Commits](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#remove-commits)
- [Regenerate SQL Diagrams and Function Docs](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#regenerate-sql-diagrams-and-function-docs)
- [Change a SQL Diagram](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#change-a-sql-diagram)
- [Add Search Synonyms](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#add-search-synonyms)

## Start Writing

When you're starting a new docs project:

1. Switch to `gh-pages`: `git checkout gh-pages`. This helps to prevent your new branch from inheriting commits from another branch. If that happens, though, you can always [remove](#remove-commits) them.
2. Create a new branch: `git checkout -b "<your branch name>"`.
3. Write.
4. List the files you've changed: `git status`.
5. Stage your changes for commit: `git add .` (stage all changed files) or `git add <filename>` (stage a specific file).
6. Commit your changes: `git commit -m "<concise message describing changes>"`.
7. Start the [Review](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#get-reviewed) workflow.

## Get Reviewed

Once you're ready to have work reviewed:

1. If you've made lots of little commits that aren't meaningful on their own, [squash](#squash) some of them.
2. Push your local branch to the server (first time): `git push -u origin <branch name>`. 
3. Go to the [docs repo](https://github.com/cockroachdb/docs) in the UI, create a pull request with a brief description, and assign a reviewer.
4. Edit your local branch based on feedback.
5. Push edits to the server: `git push`.
6. Once you get LGTM from the reviewer, merge the PR and delete the remote branch.
7. Switch to `gh-pages`: `git checkout gh-pages`.
8. Update `gh-pages`: `git pull`.
9. Delete the local PR branch: `git branch -d <branch name>`.

Once you've merged with `gh-pages`, TeamCity runs the files through Jekyll and syncs the output to [cockroachlabs.com/testdocs](https://cockroachlabs.com/testdocs). It's a good idea to check that everything looks good there before moving on to the [Publish](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#publish) workflow.

## Publish

Once you've merged your changes with `gh-pages`, use TeamCity to push a new version to `cockroachlabs.com/docs`:

1. Go to [teamcity.cockroachdb.com](https://teamcity.cockroachdb.com).
2. If it's your first time in TeamCity, click **Configure Visible Projects** in the upper right and move **Internal** from **Hidden projects** to **Visible projects**.
3. Under **Internal > Docs > Production Docs**, click **Run**. Make sure you click the **Run** that's to the right of the "pending" list. This runs `gh-pages` through Jekyll and syncs the output to the `\docs` directory on dreamhost. 
4. Go to [cockroachlabs.com/docs](https://cockroachlabs.com/docs) and make sure all's well.

## Release Notes

The [cockroach wiki](https://github.com/cockroachdb/cockroach/wiki/Release-Process#documentation) covers all aspects of the release notes process. Basically, Ben or another dev drafts the release notes and opens a docs PR. Once that's been merged:

1. Switch to `gh-pages`: `git checkout gh-pages`.
2. Update `gh-pages`: `git pull`.
3. Create a new branch: `git checkout -b "release-note-updates"`.
4. In the new release notes file, add links to docs, add **Doc Updates**, and make sure any Docs contributes are listed under **Contributors**. 
5. Update `version` and `build_time` in `data/strings.yml`. `version`, in particular, is very important; it's used to update links to binaries, docker builds, and release notes. Both strings are also used in examples.
6. Stage your changes for commit: `git add .` (stage all modified files) or `git add <filename>` (stage specific file).
6. Commit your changes: `git commit -m "<concise message describing changes>"`.
7. Start the [Review](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#get-reviewed) workflow.
   
## Squash Commits

While working, you'll likely make lots of little commits that aren't meaningful on their own. So before opening a PR, it's friendly to squash your commits down to one or a few meaningful ones. Here's how:

1. Switch to your branch: `git checkout <branch name>`.
2. Run: `git rebase -i gh-pages`. This will list your branch's commits in `vi`. 
3. Press `i`.
4. Reorder the commit lines so the commits you want to retain are at the top.
5. For each commit that you want to squash/meld into the ones at the top, change `pick` to `s` or `squash`.
6. Press `esc` + `:wq` + `enter`. This will save your changes and open a view of your commit messages in `vi`.
7. Press `i`. 
8. If necessary, update the message of each commit you're keeping.
9. Press `esc` + `:wq` + `enter`.

Note: After squashing commits, to push to an existing remote branch, you'll need to use the `--force` flag, e.g., `git push --force origin <branch name>`.

## Remove Commits

If you've somehow inherited unwanted commits from another branch, or if you simply want to remove a commit from your branch:

1. Switch to your branch: `git checkout <branch name>`.
2. Run: `git rebase -i gh-pages`. This will list your branch's commits in `vi`. 
3. Press `i`.
4. For each commit that you want to remove, change `pick` to `d` or `drop`.
5. Press `esc` + `:wq` + `enter`. This will save your changes and open a view of your commit messages in `vi`.
6. Press `i`. 
7. If necessary, update the message of each commit you're keeping.
8. Press `esc` + `:wq` + `enter`.

## Regenerate SQL Diagrams and Function Docs

If there have been any changes to our SQL syntax of functions, you need to regenerate our [SQL diagrams](https://github.com/cockroachdb/docs/tree/gh-pages/_includes/sql/diagrams) and [functions and operators](https://github.com/cockroachdb/docs/tree/gh-pages/_includes/sql) documentation. 

1. Update your copy of the `cockroach` repo, for example:

   ```
   $ cd src/github.com/cokroachdb/cockroach
   $ git checkout master
   $ git fetch upstream
   $ git merge upstream/master
   ```
2. Move to your copy of the `docs` repo, for example: `cd src/github/cockroachdb/docs`.
3. Switch to the branch in which you want to include sql diagram and function updates: `git checkout <branch name>`.
4. Run: `make`. 
5. Commit the changes, etc.

## Change a SQL Diagram

To make our SQL diagrams more usable and intuitive, you can:

- Rename parameters and unlink them so they don't point to our [full SQL grammar](https://www.cockroachlabs.com/docs/sql-grammar.html).
- Inline parameters so users don't have to go to our [full SQL grammar](https://www.cockroachlabs.com/docs/sql-grammar.html).

For info about making those changes, see [SQL Grammar Railroad Diagram Changes](https://github.com/cockroachdb/docs/wiki/SQL-Grammar-Railroad-Diagram-Changes)

## Add Search Synonyms

TBD