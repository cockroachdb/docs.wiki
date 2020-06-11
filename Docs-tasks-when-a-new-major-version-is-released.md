Every 6 months or so, a new version of CockroachDB is released.  This page describes the tasks that need to be done to create a new set of documentation for version N+1 from the previous major version N.  There are quite a few things to do!  At a high level, the list of tasks is shown below (this list is a modified version of the commit message for [the PR that opened up the 20.2.0-alpha.1 version]( https://github.com/cockroachdb/docs/pull/7439/) - see that commit for the exhaustive details):

- Create a new v20.2 folder, and copy the 20.1 content to it; delete the
  various "new or changed in v20.1" callouts from the copied files

- Copy includes to a new '_includes/v20.2' folder.  Delete the various "new or changed in v20.1" callouts from these files.

- Copy images to a new 'images/v20.2' folder.

- Edit image link text in the referencing documents as needed to point
  to the right places.

- Update the various YAML config files with the new version and release
  info.  Specifically:
  - Edit the base YAML config with info about the new version.  Several things get built from this, include various `docker pull` commands throughout the docs.
  - Edit the CockroachDB-specific (not CockroachCloud) YAML config file to inform the site generator that v20.2 is the new 'dev' site (with v20.1 remaining 'stable').
  - Edit the CockroachDB "local build config" YAML file to exclude the version N-2 from the build.  This speeds up local builds by only rebuilding the last 2 versions (stable and dev).  Specifically, for the 20.2 alpha, it was updated to exclude v19.2.
  - Update the releases YAML file with information about the new release version and release date.

- Create a new sidebar JSON file for v20.2.  You may need to edit it if it has pages with "v20.1" somewhere in the titles.

- Do *not* copy over anything related to CockroachCloud for v20.2.  This includes editing page frontmatter to remove build directives that pull in certain pages for CockroachCloud.  The CockroachCloud build is its own thing that we will not discuss here, except to say: leave everything Cloud-related alone, it has its own processes.

- Various edits to the 'Upgrade to CockroachDB v20.2' docs, changing
  version references as appropriate, and removing some version-specific
  limitations.

- Update the base YAML config to use more specific version information
  as required by templates in the `install-cockroachdb-linux` etc. pages

- Miscellaneous edits to CLI output as appropriate.

- You will need to add a stub release notes page for the new version (in this case v20.2.0-alpha.1) to get the build to work.  You _could_ generate release notes and do a site upgrade and the (usually giant) first alpha release notes all in one PR, but I recommend keeping them separate.  You want to get the site upgrade done as fast as possible to minimize the divergence between the PRs/edits people are making to the previous version (v20.1 in this case) and the new version (v20.2).

- Final step, probably best completed after getting the new version merged and live on the site: depending on how quickly you were able to get all of the above done, you will need to port a number of patches forward manually to the new version.  Basically all the edits to v20.1 that occurred between when you created your v20.2 branch and the time of merge must be ported forward.

- Separate but highly related: Once you merge the new site updates, you should have a stub release notes page for the new version.  Now you can generate the release notes and start editing them!  (Tip: another reason to keep these as separate PRs is so that you can work on them concurrently.  The first alpha release notes PR will be huge, and take a long time to edit/review.  Being able to flip between branches and work on them separately should help things go slightly faster.)

Note: many of the mechanical edits / copying of files described above can be accomplished by running the script in `scripts/bump_major_version.py`, which will do a lot of stuff for you.  See the documentation in the script file for details.

Finally, keep in mind that the work for the 20.2.0-alpha.1 release took me (Rich) about a person-week of time, all told.  Between all of the tasks required to get the new site version in shape, and editing the new big set of release notes for a first alpha, it took _much_ longer than I thought it would.  My recommendation is basically to set aside a work week.