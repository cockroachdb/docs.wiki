## Setup
To modify the railroad diagram, you must already have:

1. [Built CockroachDB from source](https://www.cockroachlabs.com/docs/install-cockroachdb.html).
2. Your `docs` directory must be part of your `$GOPATH`. The easiest way to do this is to add a symlink to the docs directory in your `$GOPATH`:
~~~
ln -s /path/to/docs $GOPATH/src/github.com/cockroachdb
~~~

If you're generating a railroad diagram for the first time, install the `docgen` tool:

1. Go to the `cockroach` repo.
2. Checkout master.
3. `git pull`
4. `make`
5. `go install ./pkg/cmd/docgen`

This should also be done periodically.

## Structure
The railroad diagrams are handled in `cockroach/pkg/cmd/docgen/diagrams.go` in the block beginning `specs := []stmtSpec`.

This block contains all of the modifications we make to the default railroad diagrams. Each of these changes are structured using these functions:

| Function | Description |
|-----------|-------------|
| `name`	| The name of the .html file you want to generate (if the name ends in `_stmt`, the generate .html file's name will not include `_stmt`).<br><br>If you simply want to generate an HTML file to include in a doc, this is the only element you need to include. <br><br>__Example__: `{name: "column_def"}` doesn't change the way `column_def` displays, but does generate `column_def.html` which you can include in documentation. |
| `stmt` | Generate a new expression of the grammar using an existing grammar element as its base.You'll also want to use this with `match`, `inline`, or `replace`.<br><br>If you only want to change an existing element's display, don't use this.<br><br>__Example__: `{name: "drop_database", stmt: "drop_stmt"...` creates a new file, `drop_database.html` that uses `drop_stmt` as its base. |
| `match`	|  _(Used in conjunction with `stmt`)_ Choose which section of the element in `stmt` you want to use, selected using regex.<br><br>__Example__: `{name: "drop_database", stmt: "drop_stmt", match: regexp.MustCompile("'DROP' 'DATABASE'")}` creates a new file, `drop_database.html` that uses `drop_stmt` as its base, but selects only the path the `drop_stmt` that goes through the path that includes `DROP` and then `DATABASE`. |
|`inline`	| A comma-separated list of the name of element whose content (instead of name) you want to display in the railroad diagram; to burrow down levels, simply put the elements together in the list.<br><br>__Example__: `inline: []string{"alter_table_cmds", "alter_table_cmd"}` first surfaces the content of `alter_table_cmds`, which is `alter_table_cmd`, which then also has its contents surfaced. |
| `replace` | A list of elements whose names you want to change from what displays in the grammar to something else; the names you change them to must also be `unlinked`.<br><br>__Example__:  `replace: map[string]string{"'SCONST'": "encoding"}` changes the string `SCONST` to `encoding`.  |
| `unlink` | A list of elements you've renamed with `replace`, which must have their links to the SQL grammar removed (because those elements do not actually exist in the grammar itself).<br><br>__Example__:  `unlink: []string{"name", "encoding"}`|
| `nosplit` | Can prevent [what appears to be infinite recursion](https://cloud.githubusercontent.com/assets/882976/26740446/92f17ea6-47a3-11e7-9e37-90379d75c9cb.png) when many elements have been `inline`d. **Important:** `match` and `exclude` will be ignored if `nosplit` is specified.<br><br>__Example__: `nosplit: true` |

#### Help Determining Text for Replaces

You can print the railroad diagram's BNF text (which is what your `replace` statements execute on), by printing some of the output to a file. In `main.go`, change the following block:

~~~ go
if err != nil {
  log.Fatal(err)
  }
  for from, to := range s.replace {
  g = bytes.Replace(g, []byte(from), []byte(to), -1)
} 
~~~

to:

~~~ go
if err != nil {
  log.Fatal(err)
  }
  fmt.Println(s.name, string(g))
  for from, to := range s.replace {
  g = bytes.Replace(g, []byte(from), []byte(to), -1)
} 
~~~

After making that change, run:

~~~ shell
make > railroad.txt
~~~

The generated file will contain the text you need to do the find/replace on. I recommend placing it in [Regexr](http://www.regexr.com/) and working from there.

Once you're done working, make sure to remove the `fmt.Println(s.name, string(g))` line.

## Making Changes

1. Before making any changes to the file, start a new branch in the `cockroach` repo:

    ~~~
    git checkout master
    ~~~
    ~~~
    git pull
    ~~~
    ~~~
    git checkout -b new-diagram
    ~~~

2. Add or change statement in `cockroach/pkg/cmd/docgen/diagrams.go`.
3. Navigate to root `cockroach` directory.
4. Enter `make bin/.docgen_bnfs` or `make generate` or just `make`.
   The last two are simpler but just take longer the first time. This will take a while to generate everything you need. It shouldn't produce any errors. If it does, contact a dev who's familiar with the tool (Matt Jibson at the time of writing).
5. Check that the diagrams were generated in `cockroachdb/cockroach/docs/generated/sql/bnf`
6. Copy the generated diagram. Use:

   ~~~
   cat docs/generated/sql/bnf/create_sequence_stmt.bnf | pbcopy`
   ~~~

   Or navigate to the new file and copy the content.

7. Paste at http://www.bottlecaps.de/rr/ui.
8. Click **View Diagram**. Should look correct.
9. Commit your changes.
    ~~~
    git status
    ~~~
    ~~~
    git add . 
    ~~~
    ~~~
    git commit
    ~~~
    Commit message:
    ~~~
    docs: add X diagram
    Release note: None
    ~~~

10. `git push origin`

11. Open a PR and assign an engineer to review (probably mjibson or dt)

Once the `cockroach` PR has been merged:

1. Go to `docs` repo.
2. `git checkout master`
3. `git pull`
4. Create new branch.
5. To generate SVGs for all new/changed diagrams, run the following from the `cockroachdb` dir:

    ~~~
    docgen grammar svg ./cockroach/docs/generated/sql/bnf/ ./docs/_includes/v19.1/sql/diagrams/
    ~~~
    
    The first flag points to the `.bnf` files you generated in the `cockroach` repo. The second flag points to the location in the `docs` repo where the corresponding SVG `.html` files should be generated.

    To generate a specific svg, add the `--filter` flag:
    ~~~
    docgen grammar svg … --filter=create_sequence
    ~~~

    If you're generating a new diagram, this will generate the `.html` file you need. You'll then be able to go into the `.md` file you want to use it in and add it with a line of code that looks like:
    ~~~
    {% include sql/diagrams/diagram.html %}
    ~~~
    
    If the formatting looks off, add `<div>`...`</div>`

4. Using Jekyll, check to make sure your changes look like you expect and everything's copacetic.

5. Now go ahead push your branch up to GitHub and create a pull request.

## Examples

### Inlining grammar elements
 
By default, the Railroad diagrams show only the top-level of the grammar element, which is usually its name, but can also be keywords. However, you can surface the contents of elements instead of simply displaying their names.

For an example, let's look at [execute_stmt](https://www.cockroachlabs.com/docs/sql-grammar.html#execute_stmt) As of the time of writing, it contains 3 items:
 
__`EXECUTE`__ [`name`](https://www.cockroachlabs.com/docs/sql-grammar.html#name) [`execute_param_clause`](https://www.cockroachlabs.com/docs/sql-grammar.html#execute_param_clause)
 
`EXECUTE` is a keyword (hence all caps), but the other two are elements of the grammar which only display their names.
 
 Let's say that we actually want to show the _stuff_ that belongs to [`execute_param_clause`](https://www.cockroachlabs.com/docs/sql-grammar.html#execute_param_clause) –– we can do that with the `inline` parameter.
 
` {name: "execute_stmt", inline: []string{"execute_param_clause"}}`

However, looking at what's inside of it, it's not enormously useful (just [`expr_list`](https://www.cockroachlabs.com/docs/sql-grammar.html#expr_list)), so we also want to surface its content:

` {name: "execute_stmt", inline: []string{"execute_param_clause", "expr_list"}}`

At this point we're showing that the execute_param_clause as an optional, parenthesis-enclosed list of `a_expr`s. However, `a_expr` is a pretty knotted and unwieldily beast, so we'd probably elect to stop burrowing at that point.

## Helper scripts

### `tvg`

@rmloveland wrote the following script to automate most of these steps:

``` perl
#!/usr/local/bin/perl -s

use strict;
use warnings;
use autodie;
use feature qw/ say /;

our ( $verbose, $filter );
my @versions = qw/ v19.2 /;

die qq[Usage: tgv [-verbose, -filter=FILTER_ARG]\n] unless defined($filter);

my $cockroach_dir = qq[$ENV{HOME}/go/src/github.com/cockroachdb];

my $docgen_binary = qq[$ENV{HOME}/go/bin/docgen];

my $docs_dir = $ENV{COCKROACH_DOCS_REPO};
unless ( defined $docs_dir ) {
    $docs_dir = qq[$cockroach_dir/docs];
}

my $code_dir = $ENV{COCKROACH_CODE_REPO};
unless ( defined $code_dir ) {
    $code_dir = qq[$cockroach_dir/cockroach];
}

sub build_new_docgen_binary {
    my $cmd = qq[go install ./pkg/cmd/docgen];
    say qq[\$ cd $code_dir] if $verbose;
    say qq[\$ $cmd]         if $verbose;
    chdir($code_dir) && system $cmd;
}

sub generate_cockroach_bnfs {
    my $cmd = qq[make bin/.docgen_bnfs];
    say qq[\$ cd $code_dir] if $verbose;
    say qq[\$ $cmd]         if $verbose;
    chdir($code_dir) && system $cmd;
}

sub generate_docs_svgs {

    for my $version (@versions) {
        my $filter_arg = $filter ? qq[--filter=$filter] : '';
        my $cmd = <<"EOF";
$docgen_binary grammar svg $code_dir/docs/generated/sql/bnf/ $docs_dir/_includes/$version/sql/diagrams/ $filter_arg
EOF
        say qq[\$ cd $cockroach_dir] if $verbose;
        say qq[\$ $cmd]              if $verbose;
        chdir($cockroach_dir) && system $cmd;
    }
}

build_new_docgen_binary();
generate_cockroach_bnfs();
generate_docs_svgs();

__END__

$ export COCKROACH_DOCS_REPO=$HOME/go/src/github.com/cockroachdb/docs
$ export COCKROACH_CODE_REPO=$HOME/go/src/github.com/cockroachdb/cockroach
$ tgv -filter=import
```

#### To use `tvg`:
1. `brew install perl`
1. Copy the script definition to a file named `tgv`
1. Edit the following lines in `tgv`:
    - `my @versions = qw/ v2.0 v2.1 v19.1 /;` (Add or remove space-delimited doc versions)
    - `export COCKROACH_DOCS_REPO=$HOME/go/src/github.com/cockroachdb/docs` (Change to match your `docs` repo path)
    - `export COCKROACH_CODE_REPO=$HOME/go/src/github.com/cockroachdb/cockroach` (Change to match your `cockroach` repo path)
1. `tvg -filter=<statement-strings>` where _`<statement-strings>`_ filters the diagrams that you want to build from the latest `cockroach` repo.
1. Check `docs/_includes/version/sql/diagrams/` for the new diagram file for all versions specified in the `tvg` file.
1. Make sure to include the new image file in the statement's dedicated documentation page.
1. Go to your docs repo, run `make standard`, and check the page where you included the image file. It should be rendered in HTML.

#### What `tvg` does
1. Builds a new `docgen` binary to `$HOME/go/bin/docgen`.
1. Uses the `docgen` binary to generate BNF files for filtered statements to `cockroach/docs/generated/sql/bnf/`. If no filter is specified, it generates all statements.
1. Generates SVG diagrams (HTML files) to `docs/_includes/version/sql/diagrams/` from the BNF files of filtered statements, for all versions specified in the `tvg` file.