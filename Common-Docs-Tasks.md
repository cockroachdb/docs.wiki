This page provides instructions for common docs tasks. It's intended for internal CockroachDB contributors working from branches in the docs repo rather than from external forks. 

**Note:** With `git`, there are many ways to reach the same outcome. The `git` steps here are based on Jesse's current workflow. If there's a better/more efficient way to do something, please let him know. You can also use the [GitHub Desktop app](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#using-github-desktop).

- [Start Writing](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#start-writing)
- [Get Reviewed](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#get-reviewed)
- [Publish](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#publish)
- [Release Notes](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#release-notes)
- [Squash Commits](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#squash-commits)
- [Remove Commits](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#remove-commits)
- [SQL Diagrams and Function Docs](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#generated-docs-sql-diagrams-and-function-tables)
- [Updating the Interactive SQL Help Text](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#updating-the-interactive-sql-help-text)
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
    - Use `make cockroachcloud` to build Managed CockroachDB docs.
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

See the [cockroach wiki](https://cockroachlabs.atlassian.net/wiki/spaces/ENG/pages/73105625/Release+process).
   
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

## Generated Docs (SQL Diagrams and Function Tables)

We generate SQL [syntax diagrams](https://en.wikipedia.org/wiki/Syntax_diagram) and function syntax tables from source code using an internal tool called [`docgen`](https://github.com/cockroachdb/cockroach/tree/master/pkg/cmd/docgen).

When you build `cockroach` from source, the [makefile](https://github.com/cockroachdb/cockroach/blob/master/Makefile) calls `docgen` to generate BNF files for SQL diagrams to `docs/generated/sql/bnf` and function table markdown files to `docs/generated/sql`. The following lines are included in the `cockroach` makefile:
``` make
bin/.docgen_bnfs: bin/docgen
	docgen grammar bnf docs/generated/sql/bnf --quiet
	touch $@

bin/.docgen_functions: bin/docgen
	docgen functions docs/generated/sql --quiet
	touch $@
```

When support for new SQL statements or functions is added, you need to generate new diagrams or tables with `docgen` and add, commit, and push them to the docs repo as a part of your doc update PR. When syntax or usage is updated, you need to regenerate the diagrams/tables and replace old ones.

If you want to generate the doc files more quickly, you can run `docgen` manually. Every time you use `docgen` manually, make sure that you first do the following:

1. Go to your local copy of the `cockroach` repo.
2. `git checkout master`
3. `git pull`
4. `make` (this takes a minute)
5. `go install ./pkg/cmd/docgen`


### SQL Diagrams (also called "railroad diagrams")

When you generate new SVG diagrams, make sure that you copy them over to the docs repo, in `docs/_includes/<version>/sql/diagrams/` for each version of CockroachDB for which the changes were made. 

To make our SQL diagrams (also called "railroad diagrams") more usable and intuitive, you can also:
- Rename parameters and unlink them so they don't point to our [full SQL grammar](https://www.cockroachlabs.com/docs/sql-grammar.html).
- Inline parameters so users don't have to go to our [full SQL grammar](https://www.cockroachlabs.com/docs/sql-grammar.html).

For info about generating SQL diagrams and making custom edits to diagrams, see [SQL Grammar Railroad Diagram Changes](https://github.com/cockroachdb/docs/wiki/SQL-Grammar-Railroad-Diagram-Changes).

### Functions

When you generate new markdown tables, make sure that you copy them over to the docs repo, in `docs/_includes/<version>/sql/` for each version of CockroachDB for which the changes were made.

To generate new function tables manually using `docgen`:
1. `cd $HOME/go/bin`
1. `./docgen functions $HOME/go/src/github.com/cockroachdb/docs/_includes/<version>/sql` for each version of CockroachDB for which the changes were made.

`docgen` pulls the description strings and function syntax from the function definitions in `cockroach/pkg/sql/sem/builtins/`. [`funcs.go`](https://github.com/cockroachdb/cockroach/blob/master/pkg/cmd/docgen/funcs.go) handles the function tables with function syntax for all [supported functions](https://www.cockroachlabs.com/docs/stable/functions-and-operators.html).

## Updating the Interactive SQL Help Text

When support for new SQL statements is added to `cockroach`, or existing SQL statement support is updated, the [`pkg/sql/parser/sql.y`](https://github.com/cockroachdb/cockroach/blob/master/pkg/sql/parser/sql.y) SQL grammar file is updated. Part of this update to the grammar file includes adding or editing the help text that describes the syntax and behavior of a particular statement. At the bottom of the help text is a link to that statement's documentation page, written as `%SeeAlso: WEBDOCS/statement.html`. 

Prior to v20.2, this help text was entirely the responsibility of the engineer(s) working on the statement. Because statements are often added before documentation is available, and because engineering is not responsible for user-facing SQL statement documentation, the links added could point to the wrong page, or to no page at all. Starting in v20.2, if a documentation page does not exist for a statement, there will be no doc link. It is the writer's responsibility to add the link in the help text. 

When you add a documentation page for a *new* SQL statement, or when you update the page name for a SQL statement, you must add/update the link to that page in the statement's help text in [`pkg/sql/parser/sql.y`](https://github.com/cockroachdb/cockroach/blob/master/pkg/sql/parser/sql.y). To do this:

1. Create a new branch on your local fork of the [`cockroach` repo](https://github.com/cockroachdb/cockroach). Name it something like "docs-link-create-foo".
1. Open `pkg/sql/parser/sql.y`, and find the `CREATE FOO` statement help text (it should start with `// %Help: CREATE FOO`).
1. Locate the end of the help text (i.e., a break in the lines starting with `//`), and insert the following two lines: 
    ```
    //
    // %SeeAlso: WEBDOCS/create-foo.html
    ```
    where `create-foo.md` is the name of the markdown file documenting the `CREATE FOO` statement.
1. Save the file, stage and commit the change following the commit message guidelines (the commit title should begin with "`docs:`"), and then push the change to a new remote branch on your `cockroach` fork.
1. Open a pull request from the remote branch on your `cockroach` fork. In the PR description, link to the docs issue for the new statement, and, if it makes sense, to the feature PR in `cockroach`.

**Tip**: Look over the help text for a SQL statement before you start documenting the statement. This can help you come up with examples, better understand usage, and focus on which syntax/behavior aspects are the most important. 

**Note**: When you *change* the name of a SQL statement docs file (or any docs file for that matter), always add `redirect`s from the file's previous name!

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