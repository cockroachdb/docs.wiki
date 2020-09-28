This page provides a brief overview of writer tasks related to release notes.

## Release note rotation

See the [Release Schedule](https://cockroachlabs.atlassian.net/wiki/spaces/ENG/pages/48431105/Release+Schedule).

## Release note docs

The assigned writer for a release needs to provide release notes for the release.

For instructions, see the [Release Process](https://cockroachlabs.atlassian.net/wiki/spaces/ENG/pages/73105625/Release+process#Releaseprocess-18.Updatedocs) document. 

## "Withdrawing" a release

If a release is affected by a critical bug, the release notes for that release must be updated:

1. Remove the "## Downloads" and "## Docker image" sections from the release notes page.
2. Add a warning callout (`site.data.alerts.callout_danger`) to the top of the release notes page. The callout should contain a brief description of the bug, a link to any relevant technical advisory pages, and a link to the next release containing the fix.
3. In `releases.yml`, add `withdrawn: true` to the bottom of the release's entry. This marks the release as "withdrawn" on the releases index page, and removes the download link.