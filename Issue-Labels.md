The following is a complete list of the label groups and misc. labels used on docs issues:

 * A-rea (the product area that an issue belongs to)
   * A-channel&hosted
   * A-core
   * A-docs-infrastructure
   * A-general
   * A-ops&tools
   * A-sql
   * A-ui/cli
 * C-ategory (the high-level issue category)
   * C-enhancement: New product functionality. This goes with `O-roadmap` or `O-release-note`.
   * C-follow-up: Follow-up work for already merged `O-roadmap` or `O-docs-project` work.
   * C-incorrect-or-unclear-info
   * C-known-limitation
   * C-missing-info
   * C-more-examples-needed
   * C-something-broken
   * C-wishlist: Ideas for future consideration.
 * O-rigin (the source of the issue)
   * O-community: External users.
   * O-docs-project
   * O-sales-eng
   * O-internal: Internal users.
   * O-release-note
   * O-roadmap
 * P-riority
   * P-0: Urgent; must be done in next 2 weeks.
   * P-1: High priority; must be done this release.
   * P-2: Normal priority; secondary task.
   * P-3: Low priority; nice-to-have.
 * X (close reason)
   * X-duplicate: Duplicate of another issue.
   * X-invalid: Unable to reproduce, not actually an issue, etc.
   * X-wontfix: A legitimate issue, but we’re not going to fix it.

There are some other, useful labels that we’ll keep ungrouped, since they indicate special conditions that don’t otherwise fall in a group:

 * fixitday: Issues fixed during a Fixitday event.
 * help-wanted
 * in progress: Added by waffle.io when an issue is associated with an open PR.
 * ready: Auto-added to `O-release-note` issues. This moves an issue into the "Next" column in our waffle view. Do we need this?
 * training
 * wtd-writing-day: Reserved for CockroachDB participation in the WTD open source writing day.