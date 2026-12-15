# Chai Katha APK build

CI that builds the Chai Katha waiter APK from the private source repo
`kamssofficial/chai-katha-android`, runs its phone test on an Android emulator, and leaves the
result as a draft release in this repo.

Nothing of the shop's is in here: no menu, no prices, no data. The source is read with a read-only
deploy key that is valid for that one repo and nothing else, and is not copied here.

The build drafts a release here. Moving a build into the shop's release repo is done by hand after
the draft has been checked, so a build reaches a phone only after someone has looked at it.

Run it from the Actions tab: pick the commit in the source repo and the build number N, which sets
versionCode 1000+N, versionName 3.0.N.
