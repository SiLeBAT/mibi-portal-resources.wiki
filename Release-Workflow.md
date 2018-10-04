# Release workflow
1. Decide a commit on `develop` is a release candidate.
2. Based on the current version number & feature set, determine the new version number (see Semantic Versioning: https://semver.org/)
3. Create a release branch from `develop` (where `${version_number}` is the actual new version number e.g. 1.2):
````
    >git checkout -b release-${version_number} develop
````
4. On the `release` branch, update the version using `npm version` (see https://docs.npmjs.com/cli/version - exact command depends on release type i.e. patch, minor or major)
5. Commit the version bump:
````
  >git commit -a -m "Bumped version number to ${version_number}"
`````
6. Run `npm audit fix`
7. Do regression tests & fix bugs
8. DO NOT add new features to this branch
9. Update the FAQ
10. When the state of the release branch is ready to become a real release (bugs fixed & testing gave the OK), merge into master:
````
  >git checkout master
  >git merge --no-ff release-${version_number}
  >git tag -a ${version_number}
````
11. Build & deploy master branch: This is handled by the appropriate Jenkins Job.
12. Merge release branch back into develop:
````
  >git checkout develop
  >git merge --no-ff release-${version_number}
````
13. Delete the release branch:
````
  >git branch -d release-${version_number}
````