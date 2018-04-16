This page documents some scripts that may be of use when working on docs for CockroachDB.

- [tgv](#tgv)
- [start-local-cluster](#start-local-cluster)

<a name="tgv" />

## tgv - generate railroad diagrams more easily

We have to [generate railroad diagrams from CockroachDB's BNF](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#regenerate-sql-diagrams-and-function-docs), which can be a little fiddly.

The script below automates some of the fiddling.

TGV is a type of high-speed train.  Get it? 😄 

It looks for the cockroach source code and the docs directory in either:

- The standard "GOPATH" locations, e.g., `~/go/...`, or
- In `COCKROACH_DOCS_REPO` and `COCKROACH_CODE_REPO`, respectively (since I don't like storing `docs` in the deeply nested golang directory hierarchy)

Note: it also rebuilds the `docgen` command automatically every time, since for some reason that helps it to work. 🤷‍♂️ 

Stick it in your `PATH` and run it as shown below.  It only takes one argument, the filter you want to pass in to `docgen`.  It will print a help message if it doesn't get any arguments.

```
$ tgv
Usage: tgv FILTER_ARG
$ tgv stmt_block
GOPATH set to /Users/rloveland/go
Running make with -j4
make: `bin/.docgen_bnfs' is up to date.
/Users/rloveland/go/bin/docgen grammar svg /Users/rloveland/go/src/github.com/cockroachdb/cockroach/docs/generated/sql/bnf/ /Users/rloveland/work/code/docs/_includes/sql/v2.1/diagrams/ --filter=stmt_block

generating svg of stmt_block (/Users/rloveland/go/src/github.com/cockroachdb/cockroach/docs/generated/sql/bnf/stmt_block.bnf)
```

It's not super well-tested, but it works on my machine (tm).  It should work on any Mac since they will already have `perl` installed.

~~~ perl
#!/usr/bin/env perl

use strict;
use warnings;
use autodie;
use feature qw/ say /;

our $DEBUG = undef;

die qq[Usage: tgv FILTER_ARG\n] unless scalar @ARGV >= 1;
my $filter = shift @ARGV;

my $cockroach_dir = qq[$ENV{HOME}/go/src/github.com/cockroachdb];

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
    chdir($code_dir) && system $cmd;
}

sub generate_cockroach_bnfs {
    my $cmd = qq[make bin/.docgen_bnfs];
    chdir($code_dir) && system $cmd;
}

sub generate_docs_svgs {
    my $cmd = <<"EOF";
$ENV{HOME}/go/bin/docgen grammar svg $code_dir/docs/generated/sql/bnf/ $docs_dir/_includes/sql/v2.1/diagrams/ --filter=$filter
EOF

    say $cmd if $DEBUG;

    chdir($cockroach_dir) && system $cmd;
}

build_new_docgen_binary();
generate_cockroach_bnfs();
generate_docs_svgs();
~~~

<a name="start-local-cluster" />

## start-local-cluster - fire up a local cluster of N nodes, quickly

This script (and its ugly friend `stop-local-cluster`) are convenient for firing up and tearing down local clusters with an arbitrary number of nodes.

They are partially the output of a learning exercise, and partially lighter-weight alternatives to [roachprod](https://github.com/cockroachdb/roachprod) that met my simpler needs since I don't need all of `roachprod`'s cloud and other features.  Usually (so far) I am running a local cluster in "insecure" mode to do some documentation work.  (This may evolve to generate certs soon since testing the usability of the security features is important.)

Stick the scripts below in your PATH and use as shown.  They will spin up and tear down local clusters for you.

Note: The local cluster will be ephemeral.  If your machine reboots or crashes, it's gone.  Make sure to keep the SQL/CSV/etc. you are using in a file saved to disk.

```
$ start-local-cluster
Usage: start-local-cluster N

$ start-local-cluster 13
# 13 nodes spin up and print stuff, get initialized, etc.

$ cockroach sql --insecure --port=26500 # uses ports starting at this number
```

Admin UI addresses start at port [8888](http://localhost:8888) and are incremented for each node.

Logs and such are stored in `$TMPDIR/node1` and up.

To kill everything cockroach-related on the machine with a bazooka, do

```
$ stop-local-cluster
```

Note: THIS GOES NUCLEAR on all cockroach processes on your system using `pkill`.  This may be updated in future but it's not clear it's worth doing.  If we gave the clusters different names, this would be worth doing.  Although at that point you should just use `roachprod` and get off the local machine.

Finally, here are the programs.  They are written in Perl and should run on any Mac.

start-local-cluster:

~~~ perl
#!/usr/bin/env perl

use strict;
use warnings;
use feature qw/ say /;
use Socket;
use POSIX;
use List::Util qw/ all /;

die qq[Usage: start-local-cluster N\n] unless scalar @ARGV >= 1;

my $nodes   = shift @ARGV;
my $DEBUG   = undef;
my $VERBOSE = undef;

my $TMPDIR = $ENV{TMPDIR};
$TMPDIR =~ s{/$}{};

$ENV{COCKROACH_PORT} //= 26500;
my $crdb_port = $ENV{COCKROACH_PORT};

my $crdb_bin = qq[$ENV{HOME}/bin/cockroach];

sub build_join_argument_string {
    ## Array -> Array[String]
    my @http_ports = @_;

    my $result = join ',', map { qq[localhost:$_] } @http_ports;

    return $result;
}

# start up the nodes!

sub start_nodes {
    my $nodes = shift;
  NODE: for my $n ( 0 .. ( $nodes - 1 ) ) {
        my $node      = qq[node$n];
        my $http_port = 8888 + $n;
        my $min       = $crdb_port;
        my $port      = $min + $n;
        my $max       = $min + $nodes;

        my @ports = ( $min ... ( $max - 1 ) );
        my $port_in_use_p = port_in_use_p($port);

        if ($port_in_use_p) {
            say qq[VERBOSE:\nSKIPPING - PORT $port - IN USE: $port_in_use_p\n]
              if $VERBOSE;
            next NODE;
        }
        my $join_args = build_join_argument_string(@ports);

        my $TMPDIR = $ENV{TMPDIR};
        my $cmd =
qq[$crdb_bin start --insecure --store=$TMPDIR/$node --host=localhost --port=$port --http-port=$http_port  --join=$join_args];

        say qq[DEBUG:\n$cmd\n]   if $DEBUG;
        say qq[VERBOSE:\n$cmd\n] if $VERBOSE;

        do {
            my $pid = fork();
            if ( $pid == 0 ) {

                # Child
                exec $cmd;
            }
            elsif ( $pid == -1 ) {
                die qq[FORK FAILED: $!\n];
            }
            else {
                # Parent
                waitpid( $pid, WNOHANG );
            }
        } unless $DEBUG;
    }
}

sub maybe_init_cluster {
    my $cmd = qq[$crdb_bin init --insecure --host=localhost --port=$crdb_port];
    my $TMPDIR = $ENV{TMPDIR};
    my @ns     = 0 .. $nodes - 1;
    my @nodes  = map { qq[$TMPDIR/node$_] } @ns;

    if ($DEBUG) {
        say qq[DEBUG:\n$cmd\n];
    }
    else {
        say qq[VERBOSE:\n$cmd\n] if $VERBOSE;
        system $cmd;
    }
}

sub port_in_use_p {

    # http://www.perlmonks.org/?node_id=759131
    my $port    = shift;
    my $host    = 'localhost';
    my $timeout = 30;
    my $proto   = getprotobyname('tcp');
    my $iaddr   = inet_aton($host);
    my $paddr   = sockaddr_in( $port, $iaddr );

    socket( SOCKET, PF_INET, SOCK_STREAM, $proto ) || warn "socket: $!";

    eval {
        local $SIG{ALRM} = sub { die "timeout" };
        alarm($timeout);
        connect( SOCKET, $paddr ) || error();
        alarm(0);
    };

    if ($@) {
        close SOCKET || warn "close: $!";

        # print "$hostname is NOT listening on tcp port $portnumber.\n";
        return 0;
    }
    else {
        close SOCKET || warn "close: $!";

        # print "$hostname is listening on tcp port $portnumber.\n";
        return 1;
    }
}

start_nodes($nodes);
sleep 5;    # Nodes need time to start up
maybe_init_cluster();
~~~

stop-local-cluster:

~~~ perl
#!/usr/bin/env perl

use strict;
use warnings;
use autodie;
use File::Path qw/ remove_tree /;

my $cmd = qq[pkill cockroach];
system($cmd);

chdir $ENV{TMPDIR};
my @store_dirs = glob "node*";
for my $dir (@store_dirs) {
    remove_tree( $dir, { verbose => 1, safe => 1, } );
}
~~~