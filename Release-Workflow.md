!IMPORTANT! Please read: https://nvie.com/posts/a-successful-git-branching-model/ - especially the section 'Release branches', as this workflow is based on the information provided in the article.

* The repositories `mibi-portal-client`& `mibi-portal-server` will from now on be referred to as the `APP_REPOS`
* The repository `environmental-configs` will from now on be referred to as the `CONFIG_REPO`
* The repository `master-data` will from now on be referred to as the `DATA_REPO`
* The repository `environment-configs` will from now on be referred to as the `CONFIG_REPO`

## Release candidate preparation

### `APP_REPOS & DATA_REPO & CONFIG_REPO`
1. Decide a commit on `develop` is a release candidate.
2. Based on the current version number & feature set, determine the new version number (see Semantic Versioning: https://semver.org/). For the `APP_REPOS` the ZenHub Release Report can aid in identifying features currently found in the snapshot.
3. Create a release branch from `develop` (where `${version_number}` is the actual new version number e.g. 1.2) for each of the `REPOS`:
````
    >git checkout -b release-${version_number} develop
    >git push --set-upstream origin release-${version_number}
````
4. On the `release` branch, update the version using `npm version` with the `--no-git-tag-version` flag set (see https://docs.npmjs.com/cli/version - exact command depends on release type i.e. patch, minor or major)
`````
>npm --no-git-tag-version version [major|minor|patch]
`````
5. Commit the version bump:
````
  >git add .
  >git commit -a -m "Bumped version number to v${version_number}"
  >git push
`````
6. In ZenHub: rename the client & server release-snapshot to client-rc-${version-number} & server-rc-${version-number}, respectively.  Create new client-snapshot & server-snapshot releases.
7. Deploy release branch on QA server using the appropriate Jenkins Job (mibi-portal Nightly) - change the default deployed branches to the appropriate versions. The NOLAR server could host develop during the release period.

## Release candidate testing
1. Do regression tests & fix bugs
2. DO NOT add new features to this branch
3. Update the FAQ, if necessary

## Release candidate deployment

### `APP_REPOS` & `DATA_REPO`

1. When the state of the release branch is ready to become a real release (bugs fixed & testing gave the OK), merge into master (note ${version_number} variable in the `DATA_REPO` has the value 'next'):
````
  >git checkout master
  >git pull
  >git merge release-${version_number}
  >git tag -a v${version_number}
  >git push
````
2. Build & deploy master branch on PROD server: This is handled by the appropriate Jenkins Job. (see [Deployment](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Deployment-of-Mibi-Portal))


## Release candidate post-deployment

### `APP_REPOS` & `DATA_REPO`
1. Merge release branch back into develop (note ${version_number} variable in the `DATA_REPO` has the value 'next'):
````
  >git checkout develop
  >git merge --no-ff release-${version_number}
````
2. Delete the release branch:
````
  >git branch -d release-${version_number}
````
3. In the mibi-portal server codebase, rename the folder admin-util/migration/next-release folder to 'to{version}' and create a new, empty next-release folder.  Commit the change.
4. In ZenHub: rename the client-rc-${version-number} & server-rc-${version-number} to client-${version-number} & server-${version-number}, respectively. 
5. On the jenkins server, change the default deployed branches back to develop for the job: mibi-portal Nightly


# Artifact keys
|Date|Client|Server|Data|Config|
|----|------|------|----|------|
||1.3.0|2.0.0|1.0.0|1.0.0|