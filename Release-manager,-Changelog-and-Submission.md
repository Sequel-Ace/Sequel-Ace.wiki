**Submission process is partially automated these days and should take much time.**
### Prerequisites
- Run terminal and `cd` to the project folder
- Verify you are running ruby > 2.6.0 (`ruby -v`) - if not, install `rvm` (check [here](https://rvm.io))
- Verify you are running ruby-gems > 3.1.0 (`gem -v`) - if not, update via `gem update --system`
- Verify you are running Bundler > 2.1.0 (`bundle -v`) - if not, install via `gem install bundler` (if it doesn't work, update via `gem update --system` or `gem update bundler`)
- Install all dependencies via `bundle install`
- Verify you have `.env` file in `fastlane` folder with `GITHUB_TOKEN` variable (`GITHUB_TOKEN="_token_"`) - this is required for fastlane to open a PR in our repo (For more info, check Fastlane [docs](https://docs.fastlane.tools/best-practices/keys/))

**Done!**

### Release manager steps for AppStore submission
1. Verify you are on `main` branch, there are no changes and branch `changelog` doesn't exist
2. Run `bundle exec fastlane generate_changelog` and wait until script finishes and creates PR on GitHub
3. On AppStore Connect - create new version (this should match XCode version - three numbers - `3.0.0` for example)
4. Add generated changelog (not everything + polish it little bit to be user friendly) from PR for the new created version to English U.S. locale on AppStore Connect - these will be then copied to all languages by our fastlane script
* Note: AppStore requires the changelog since beginning of June 2019 so please don't add only common sentences like we did previously. Always add both - text and changelog news.
5. Merge Changelog PR created by Fastlane script, switch back to `main` branch
6. Create and upload build to the AppStore Connect
7. Submit

**That's it. 🎉**

### Release attachment naming and tags naming

Release attachments naming:
- `Sequel-Ace-x.x.x.zip` for releases - there is no reason to append anything
- `Sequel-Ace-x.x.x-betax.zip` for betas
- `Sequel-Ace-x.x.x-rcx.zip` for release candidates

Tags naming:
- `beta/x.x.x-buildNumber` for beta and release candidates
- `production/x.x.x-buildNumber` - for production

***

## FAQ
Q: **I need to bump app build number, how can I do it?** (950 => 951)

A: This is automatically done via Fastlane. Run `bundle exec fastlane increment_build`. **Never do this manually in our project in XCode!**