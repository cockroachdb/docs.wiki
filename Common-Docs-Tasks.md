This page provides instructions for common docs tasks. It's intended for internal CockroachDB contributors working from branches in the docs repo rather than from external forks. 

**Note:** With `git`, there are many ways to reach the same outcome. The `git` steps here are based on Jesse's current workflow. If there's a better/more efficient way to do something, please let him know. You can also use the [GitHub Desktop app](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#using-github-desktop).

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

1. Move to your copy of the docs repo: `cd src/github/cockroachdb/docs`.
1. Make sure you're on the `master` branch: `git checkout master`. 

   This helps to prevent your new branch from inheriting commits from another branch. If that happens, though, you can always [remove](#remove-commits) them.
1. Get any recent updates to `master`: `git pull`.
1. Create a new branch: `git checkout -b "<your branch name>"`.
1. Write/edit markdown files in your text editor.
1. [Build a local version of the docs](https://github.com/cockroachdb/docs/blob/master/CONTRIBUTING.md#build-and-test-the-docs-locally) to view your changes:
    - Use `make standard` to build CockorachDB docs.
    - Use `make managed` to build Managed CockroachDB docs.
1. Check the files you've changed: `git status`.
1. Stage your changes for commit: `git add .` (stage all changed files) or `git add <filename>` (stage a specific file).
1. Commit your changes: `git commit -m "<concise message describing changes>"`.
1. If you've made lots of little commits that aren't meaningful on their own, [squash](#squash) some of them.
1. Start the [Review](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#get-reviewed) workflow.

## Get Reviewed

Once you're ready to have work reviewed:

1. Push your local branch to the server (first time): `git push -u origin <branch name>`. 
1. Go to the [docs repo](https://github.com/cockroachdb/docs) in the UI, create a pull request with a brief description.

   TeamCity runs the PR through Jekyll, syncs the output to an S3 test environment, and posts a link to the test docs as a comment in the PR. It's a good idea to check that everything looks good there before moving on.
1. In the PR, assign your initial reviewer, generally the CockroachDB engineer responsible for, or knowledgable about, the product area you're documenting.
1. Edit your local branch based on feedback.
1. Push edits to the server: `git push origin <branch name>`.
1. In the PR, assign someone from Docs to do a language/structure review. For new features, it's a good idea to assign someone from Product as well. 
1. Once you get LGTM from the reviewers, merge the PR and delete the remote branch.
1. Switch to `master`: `git checkout master`.
1. Update `master`: `git pull`.
1. Delete the local PR branch: `git branch -d <branch name>`.

## Publish

When you merge a PR, the changes are automatically published to our GitHub Pages account. 

## Release Notes

See the [cockroach wiki](https://github.com/cockroachdb/cockroach/wiki/Release-Process#update-docs).
   
## Squash Commits

While working, you'll likely make lots of little commits that aren't meaningful on their own. So before opening a PR, it's friendly to squash your commits down to one or a few meaningful ones. Here's how:

1. Switch to your branch: `git checkout <branch name>`.
2. Run: `git rebase -i master`. This will list your branch's commits in `vi`. 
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
2. Run: `git rebase -i master`. This will list your branch's commits in `vi`. 
3. Press `i`.
4. For each commit that you want to remove, change `pick` to `d` or `drop`.
5. Press `esc` + `:wq` + `enter`. This will save your changes and open a view of your commit messages in `vi`.
6. Press `i`. 
7. If necessary, update the message of each commit you're keeping.
8. Press `esc` + `:wq` + `enter`.

Note: After removing commits, to push to an existing remote branch, you'll need to use the --force flag, e.g., git push --force origin <branch name>.
## Regenerate SQL Diagrams and Function Docs

If there have been any changes to our SQL syntax of functions, you need to regenerate our [SQL diagrams](https://github.com/cockroachdb/docs/tree/master/_includes/sql/v2.0/diagrams/) and [functions and operators](https://github.com/cockroachdb/docs/tree/master/_includes/sql) documentation. 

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

## Using GitHub Desktop

You can use the [GitHub Desktop app](https://desktop.github.com/) to do most of the Docs workflow, but in an easier-to-understand UI instead of the command line.

### GitHub Desktop Setup

To install GitHub Desktop:

1. Navigate to [GitHub Desktop](https://desktop.github.com/).
2. Click **Download for macOS** (or the relevant link for your OS).
3. Follow the instructions to install.
4. Sign in to your GitHub account.

If you have the Docs repo already on your computer:

1. Navigate to **File > Add Local Repository...**.
2. Choose the repo file.
3. Click **Add Repository**.
   The Docs repo will display in the left column.

If you don't have the Docs repo:

1. In GitHub Desktop, navigate to **File > Clone Repository**.
2. On the **GitHub.com** tab, find `cockroachdb/docs`.
3. Choose a location on your computer to save the Docs files.
4. Click **Clone**.
   The Docs repo will display in the left column.

### Create a Branch

1. On `master`, **Fetch origin** to get any recent updates.
2. Create a new branch off of `master`.
   - Go to **Branch > New Branch**.
   - Enter a unique name for your branch.
   - Click **Create Branch**.

### Start Writing

1. Write / edit markdown files in your text editor.
3. Save your edits.
   A list of local changes will display in the left column of GitHub Desktop.

### Commit Changes

When you want to save your changes to your branch, go to GitHub Desktop and commit your changes to your branch:

1. Enter a **Summary**, a concise message describing changes.
2. Enter a **Description** (optional).
3. Click **Commit to [your-branch-name]**.

### Get Reviewed

Once you're ready to have work reviewed:

1. Click **Publish branch** to push your commits to the server.
2. Go to **Branch > Create Pull Request**.
3. GitHub will load in your browser. Click **Create Pull Request**.
4. In the PR, assign your initial reviewer, generally the CockroachDB engineer responsible for, or knowledgable about, the product area you're documenting.
5. Edit your local branch based on feedback.
6. [Commit changes](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#commit-changes)
7. To push edits to the server, click **Push Origin**.
8. In the PR, assign someone from Docs to do a language/structure review. For new features, it's a good idea to assign someone from Product as well.
9. Once you get LGTM from the reviewers, merge the PR and delete the remote branch.
10. In GitHub Desktop, switch to `master` by using the **Current Branch** dropdown.
11. Click **Fetch Origin** to update your local version of `master`.
12. Delete the local PR branch.
   - In GitHub Desktop, make sure your current branch is the PR branch.
   - Navigate to **Branch > Delete**.
   - Click **Delete**.