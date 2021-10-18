Describes how to make a GitHub release with pre-compiled binaries of ezEngine.

## Update Closed Issues

1. Look at closed issues without a milestone: <https://github.com/ezEngine/ezEngine/issues?q=is%3Aissue+is%3Aclosed+no%3Amilestone>
1. Assign the 'Next Release' milestone to all the "good" issues, ie. the ones that were solved, not closed as no repo, not a bug, etc.
1. Assign the 'Next Release - No Milestone' milestone to the ones that shouldn't be advertised.
1. Do the same for the closed pull requests: <https://github.com/ezEngine/ezEngine/pulls?q=is%3Apr+is%3Aclosed+no%3Amilestone>

## Update the Release Notes

1. Check out the docs repository: <https://github.com/ezEngine/docs-src>
1. Go to <https://ezengine.net/pages/releases/releases.html>
1. Create a sub-page for the new release and reference it in the release notes page.
1. Use the next milestone as reference: <https://github.com/ezEngine/ezEngine/milestones>, as well as the commits on 'dev'.
1. **DO NOT UPDATE THE LATEST VERSION YET**
    * This is read by existing installations to determine a new version. The moment you update this, users may be informed that a new version is released, so wait with this change till the very end!
1. You can already commit these changes, they will become visible online but that's not a problem.

## Preparing the branch

1. Update the precompiled tools:
    1. Run the [Update Precompiled Tools Action](https://github.com/ezEngine/ezEngine/actions/workflows/update-precompiled-tools.yml)
    1. Update the submodule reference on the ezEngine 'dev' branch
1. Make sure 'dev' builds on all platforms and all tests run
1. Open 'version.txt' in the repo root and update it with the upcoming release version. Commit this change to 'dev'.
1. Start and test all samples
1. Start and test Editor, Inspector, FileServe, etc
1. Commit fixes where necessary
1. Create a PR to 'release'
    * name = 'Release YY.M'
    * milestone = 'Next Release'
    * label = release
    * merge, DON'T squash

## Update the API docs

1. Make sure the Doxyfile has the right 'PROJECT_NUMBER' set (this could be automated in the pipeline, looking up version.txt)
1. Run the [Update API Docs Action](https://github.com/ezEngine/ezEngine/actions/workflows/update-api-docs.yml)
1. Have a look at <https://github.com/ezEngine/api-docs>. If necessary rebase and force push to remove old commits to reduce the repository size.

## Update Milestones

1. Go to <https://github.com/ezEngine/ezEngine/milestones>
1. Rename the 'Next Release' milestone to 'Release YY.M'
1. 'Close' the milestone
1. Add a new milestone named 'Next Release'

## Prepare the binary package

1. Download and extract the previous release
    * for folder size comparison
    * for top-level .bat and Readme files
1. Check out 'release'
1. Clean the repository
    1. git clean -dxf
    1. also clean sub-module 'Data\Content'
    1. also clean sub-module 'Data\Tools\Precompiled'
1. Switch to 'Release' build and compile everything
1. Create a new folder 'ezEngine.Release.YY.M' somewhere
1. Copy top-level '.bat' and 'Readme' files etc from previous release
    1. Review and update those files
1. Copy 'Data' and 'Output' folders from repository
    1. Delete 'Output/Lib'
    1. Delete all *.pdb
    1. Delete 'Data/UnitTests'
    1. Delete 'Data/Tools/Precompiled'
1. Open, transform and test editor projects
    * Testing Chambers
    * RTS
    * Asteroids
1. Start all Samples
    * Asteroids
    * ComputeShaderHistogram
    * TextureSample
1. Start all Tools
    * Inspector
1. Now all asset caches and shader caches should be up to date
1. Compare folder size to previous release
    * If significantly different, check what was added and whether it can be removed

## Draft a GitHub release

1. Go to <https://github.com/ezEngine/ezEngine/releases>
1. Look at previous release for inspiration
1. name = "ezEngine Release MONTH YEAR"
1. tag = release-YY.M
1. target = release
1. Attach your zip package
1. Mention the release notes: <https://ezengine.net/pages/releases/releases.html>
1. Mention the closed [milestone](https://github.com/ezEngine/ezEngine/milestones)
1. If any major features have been added, you can mention them directly in the GitHub release description
1. Publish the release

## Update the 'Latest Version' in the Release Notes

1. On the Release Notes page (https://ezengine.net/pages/releases/releases.html) update the latest version to what was just released.
1. Once this goes online, existing installations will start showing a notification, that a new release is available.

## Let your friends know about it

1. Twitter, etc
