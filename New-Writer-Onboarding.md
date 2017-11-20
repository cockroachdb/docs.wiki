So you’ve just started as a tech writer at Cockroach Labs. Here’s how to get started. 

- [Initial Setup](https://github.com/cockroachdb/docs/wiki/New-Writer-Onboarding#initial-setup)
- [Learn About Docs](https://github.com/cockroachdb/docs/wiki/New-Writer-Onboarding#learn-about-docs)
- [Learning About CockroachDB](https://github.com/cockroachdb/docs/wiki/New-Writer-Onboarding#learn-about-cockroachdb)

# Initial Setup

This section helps you set up the tools you'll need to write the docs and use CockroachDB. 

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
   $ brew install cmake node yarn go
   ```
   It's easy to download and use our [official release binaries](https://www.cockroachlabs.com/docs/install-cockroachdb.html), but you'll need to build from source to test features that haven't yet been released.

1. Get the CockroachDB code:

   ```
   $ go get -d github.com/cockroachdb/cockroach
   ```

1. Get the docs "code":

   ```
   $ go get -d github.com/cockroachdb/docs
   ```
   All files for the docs site live in this [`cockroachdb/docs`](https://github.com/cockroachdb/docs) GitHub repository. Most of the files we write are in the Markdown format. We then use Jekyll, a static website generator, to transform the Markdown and other files into HTML.

1. Install Bundler:

   ```
   $ gem install bundler
   ```

1. From your local copy of the docs repo, install [Jekyll](https://jekyllrb.com/) and some other dependencies for building the docs locally:

   ```
   $ cd src/github.com/cockroachdb/docs
   $ bundle
   ```

# Learn About Docs

Once your tools are set up:

1. Open the docs repo in your text editor (`src/github.com/cockroachdb/docs`).
1. Start learning about the [docs structure](https://github.com/cockroachdb/docs/blob/master/CONTRIBUTING.md#docs-structure).
1. Start learning about basic [docs style guidelines](https://github.com/cockroachdb/docs/blob/master/CONTRIBUTING.md#style-guide).
1. Get familiar with common [docs workflows](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks).
