This repo is a fork of Mopub's iOS SDK in order to apply some patches that are important to Wattpad
To update the branch used in prod with latest changes from Mopub, follow these steps:
1. Find the branch used in prod currently from Wattpad's Podfile, for example: `5.1.0_internal` branch
2. Create a new branch off this branch with naming <latest_version>_internal. For example, if we are updating to 5.3.0, then we create a `5.3.0_internal` branch off `5.1.0_internal` branch
3. Checkcout master branch, do `git pull mopub master` to pull latest changes from mopub side. If this fails, make sure `mopub` refers to mopub git repo
4. Switch back to WIP branch (5.3.0_internal in this case), do `git rebase -i origin/master` to apply changes we made on top of master, fix any problem along the way. You may consider getting rid of some changes when it is already addressed by Mopub side
5. Edit `mopub-ios-sdk.podspec.json` file and update the `version` field inside
6. Do `git add -all` and `git commit --amend` to Apply this change
7. Publish this branch to remote
8. Change wattpad's Podfile to use this change
