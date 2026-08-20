Describes how to make a GitHub release with pre-compiled binaries of ezEngine.

## Update Closed Issues

1. Look at closed issues without a milestone: <https://github.com/ezEngine/ezEngine/issues?q=is%3Aissue+is%3Aclosed+no%3Amilestone>
1. Assign the 'Next Release' milestone to all these issues.
1. Also review that the labels are correct. Especially take care to assign the **needs documentation** label for all yet undocumented changes.
1. Do the same for the closed pull requests: <https://github.com/ezEngine/ezEngine/pulls?q=is%3Apr+is%3Aclosed+no%3Amilestone>

## Write Documentation

1. Look at the items [in the current milestone](https://github.com/ezEngine/ezEngine/milestones?state=open) and go through all items with the **needs documentation** label.
1. Write or update the documentation and then remove the label form the finished items.

## Update the Version number

1. Open 'version.txt' in the repo root and update it with the upcoming release version.
1. Commit these changes to 'dev'.

## Update the precompiled tools:

1. Run the [Update Precompiled Tools Action](https://github.com/ezEngine/ezEngine/actions/workflows/update-precompiled-tools.yml)
1. Update the submodule reference on the ezEngine 'dev' branch

## Update the API docs

1. `PROJECT_NUMBER` is automatically patched by the docs pipeline.
1. Run the [Update API Docs Action](https://github.com/ezEngine/ezEngine/actions/workflows/update-api-docs.yml)
1. Have a look at <https://github.com/ezEngine/api-docs>. If necessary rebase and force push to remove old commits to reduce the repository size.

## Check the Release Template

1. See this repository: <https://github.com/ezEngine/release-template>
1. Check that its contents are still up to date. This affects the binary package generation (see below).

## Prepare the binary package

1. Run the [Build Release Package Action](https://github.com/ezEngine/ezEngine/actions/workflows/build-release-package.yml)
1. Download package and test
    1. See [Release-Test-Checklist](https://github.com/ezEngine/docs/wiki/Release-Test-Checklist)
    1. If you find any issues, commit fixes and start over
1. Now all asset caches and shader caches should be up to date
1. Zip it again with maximum compression.

## Make a Release branch

1. Make a branch off 'dev': 'releases/release-YY-M'
1. Consider making an '-rc1' branch first (see GitHub release)

## Prepare the Release Notes

1. Look at the [previous milestone](https://github.com/ezEngine/ezEngine/releases) for inspiration.
1. Use the list of PRs and issues for the [next milestone](https://github.com/ezEngine/ezEngine/milestones) as reference.

## Update Milestones

1. Go to <https://github.com/ezEngine/ezEngine/milestones>
1. Rename the 'Next Release' milestone to 'Release YY.M'
1. 'Close' the milestone
1. Add a new milestone named 'Next Release'

## Draft a GitHub release

**Make an RC1 release first, later the main release!**

Make the releases off of the release branches and use the proper tags.

1. Go to <https://github.com/ezEngine/ezEngine/releases>
1. Look at previous release for inspiration
1. name = "ezEngine Release MONTH YEAR"
1. tag = release-YY.M
1. target = release
1. Attach your zip package
1. Write the release notes
1. Mention the closed [milestone](https://github.com/ezEngine/ezEngine/milestones)
1. Publish the release

## Update the 'Latest Version' online

1. On [this page](https://ezengine.net/pages/getting-started/binaries.html) update the latest version to what was just released.
1. Once this goes online, existing installations will start showing a notification, that a new release is available.

## Let your friends know about it

1. [Twitter](https://x.com/ezEngineProject) and [Bluesky](https://bsky.app/profile/ezengine.bsky.social)
1. Discord Show & Tell channel
1. [GitHub Discussions - Announcements](https://github.com/ezEngine/ezEngine/discussions/categories/announcements)
