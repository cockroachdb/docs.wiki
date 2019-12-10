This page helps you set up the tools you'll need to write the docs and use CockroachDB. 

1. Install [Homebrew](https://brew.sh/), a macOS package manager you'll use for a few different installations:

   ```
   $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
  
1. Install the latest version of Ruby (Jekyll is a Ruby program):

   ```
   $ brew update
   $ brew install ruby
   ```

1. Install the latest version of Git, the source control system we use at Cockroach Labs:

   ```
   $ brew install git
   ```

1. Install Go and some other requirements for building CockroachDB from source:

   ```
   $ brew install autoconf cmake node yarn go
   ```
   It's easy to download and use our [official release binaries](https://www.cockroachlabs.com/docs/install-cockroachdb.html), but you'll need to build from source to test features that haven't yet been released.

1. Get the docs "code":

   ```
   $ go get -d github.com/cockroachdb/docs
   ```
   You can safely ignore the `no Go files in <docsDirectory>` error. All files for the docs site live in this [`cockroachdb/docs`](https://github.com/cockroachdb/docs) GitHub repository. Most of the files we write are in the Markdown format. We then use Jekyll, a static website generator, to transform the Markdown and other files into HTML.

1. From your local copy of the docs repo, install Bundler, [Jekyll](https://jekyllrb.com/), and some other dependencies for building the docs locally:

   ```
   $ cd go/src/github.com/cockroachdb/docs
   $ make cockroachdb
   ```

1. Get the CockroachDB code:

   ```
   $ go get -d github.com/cockroachdb/cockroach
   ```

Troubleshooting
---------------

An issue that has come up is a ```'require': incompatible library version``` error when running `make standard`. The issue seems to be caused by RVM overwriting the namespacing that the Makefile tries to do to a `gems` subdirectory. This issue was resolved with:
  
   ```
   $ rvm gemset empty
   $ touch Gemfile.lock && make standard
   ```
