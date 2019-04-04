0. !IMPORTANT! Please read: https://nvie.com/posts/a-successful-git-branching-model/ - especially the section 'Release branches', as this workflow is based on the information provided in the article.
1. Decide a commit on `develop` is a release candidate.
2. Based on the current version number & feature set, determine the new version number (see Semantic Versioning: https://semver.org/)
3. Create a release branch (one for mibi-server & one for mibi-client) from `develop` (where `${version_number}` is the actual new version number e.g. 1.2):
````
    >git checkout -b release-${version_number} develop
    >git push --set-upstream origin release-${version_number}
````
4. For the master-data repository, decide which commit on 'develop' should be used for the next release and merge this commit into the 'release-next' branch in the repository (master-data has no version numbers)
5. On the `release` branch, update the version using `npm version` with the `--no-git-tag-version` flag set (see https://docs.npmjs.com/cli/version - exact command depends on release type i.e. patch, minor or major)
`````
>npm --no-git-tag-version version [major|minor|patch]
`````
6. Commit the version bump:
````
  >git commit -a -m "Bumped version number to v${version_number}"
`````
7. Create a label in ZenHub for the release: release-${version-number}
8. Create DB migration scripts if necessary (see [Database Schema changes](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Database:-Set-up,-Schema-change-&-data-model))
9. Deploy release branch on QA server & run DB migration scripts on QA server. The NOLAR server will host develop during the release period.
10. Do regression tests & fix bugs
11. DO NOT add new features to this branch
12. Update the FAQ
13. When the state of the release branch is ready to become a real release (bugs fixed & testing gave the OK), merge into master:
````
  >git checkout master
  >git pull
  >git merge release-${version_number}
  >git tag -a v${version_number}
  >git push
````
14. Build & deploy master branch on PROD server: This is handled by the appropriate Jenkins Job. (see [Deployment](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Deployment-of-Mibi-Portal))
15. Update master-data, where appropriate & tag (in the master-data repository)
`````
    >git tag -a v${version_number}
    >git push --tags
`````
16. Run DB migration scripts on PROD server.  This is done using the appropriate Jenkins job.(see [Database](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Database:-Set-up,-Schema-change-&-data-model)) 
17. Merge release branch back into develop:
````
  >git checkout develop
  >git merge --no-ff release-${version_number}
````
18. Delete the release branch:
````
  >git branch -d release-${version_number}
````