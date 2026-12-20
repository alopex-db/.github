# Organization release-history process

The maintainer of each release-capable Alopex family product owns its release
history integration. Treat this as part of product onboarding and the normal
release cycle, including products that do not publish a release yet. Repository
maintainers should link this procedure from their own release instructions; a
repository-specific CONTRIBUTING file overrides GitHub's organization default.

## Onboard a product before its first release

1. Decide which public repository owns the product's GitHub Releases. Confirm
   that its public release notes contain only intended public information.
2. Add the product's display name and repository to `PROJECTS` in
   [`scripts/render_family_releases.py`](https://github.com/alopex-db/alopex-db.github.io/blob/main/scripts/render_family_releases.py),
   and test the generated page with representative published release metadata.
   Do not add private repositories or private release content to the public site.
3. Add a notification workflow to the product's default branch. Use the
   [existing notification workflow](https://github.com/alopex-db/alopex-skulk/blob/main/.github/workflows/notify-release-site.yml)
   as a starting point. It sends `family-release-published` to the site on a
   published, edited, or deleted release and after the product's release
   workflow completes. Change the `workflow_run.workflows` name if the product's
   release workflow is not named `Release`. If multiple workflows independently
   publish releases, cover each one. A release created by `GITHUB_TOKEN` may not
   trigger a separate release-event workflow; verify the completion path too.
4. Verify that the organization Actions secret `RELEASES_SITE_DISPATCH_TOKEN`
   is available to the repository. The fine-grained token targets only
   `alopex-db.github.io` and needs Contents write for `repository_dispatch`.
   Never place the token in source, logs, release notes, or chat. Coordinate
   token expiration and rotation with the organization owner.
5. Merge the site registry and product workflow changes through each
   repository's required review and CI. Run the notification workflow manually
   and verify that the site's deploy workflow receives `repository_dispatch`,
   builds, deploys, and displays the product's public release notes. If the
   product has no public release yet, verify notification and deployment now,
   then verify its first stable release after publication.
6. Record the product owner, repository, release workflow names, and links to
   the successful integration checks in the product's release checklist.

## Every release

1. Publish the stable GitHub Release with accurate public release notes, and
   verify that the product's release workflow and notification job succeed.
2. Follow the resulting site deploy run to completion; check the public
   [release history](https://alopex-db.github.io/releases/) for the version,
   publication date and notes. Do not equate notification success with a
   successful deployment. Drafts and prereleases are excluded from the page.
3. If notification or deployment fails, record and resolve the failed run,
   retry through `workflow_dispatch`, and verify the public page. The site's
   hourly refresh is a recovery mechanism; it is not proof that event-driven
   publication succeeded and GitHub may delay scheduled runs.
4. When release notes are edited or a release is withdrawn, verify that the
   site rebuild reflects the change. Treat failed or inaccessible source API
   responses as failed publication, preserving the previous deployed site.

## Changes to this process

When adding or changing a release pipeline, update the product's notification
workflow and this integration's checks in the same development cycle. When
rotating the organization secret, update it once, verify its repository access
policy, and run a notification and site deployment check. The organization
secret does not automatically create workflows or register new products: both
onboarding steps above remain required.
