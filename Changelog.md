New changelog entries should not be added directly to the CHANGELOG.md file. Instead add new changelog entries to a file that represents the target branch in which the changes should be pulled.

Example:

Changes for the hotfix branch go into build/hotfix-changelog.md
Changes for the dev branch go into build/dev-changelog.md

Once a release will be executed the buildmaster will fetch all new changelog entries from the xxx-changelog.md file and merge them in the CHANGELOG.md file.