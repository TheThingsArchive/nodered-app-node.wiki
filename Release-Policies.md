# Pre-releases
If you'd like to do a pre-release this is how it works.

1.  Bump package [version](https://docs.npmjs.com/cli/version) and add git tag:

	- For the first pre-release of a version:

		```bash
		npm version pre[patch|minor|major]
		```
		
	- For consecutive pre-releases of the same version:

		```bash
		npm version prerelease
		```
	
2.	[Publish](https://docs.npmjs.com/cli/publish) to a pre-release stream (aka npm tag), e.g. `refactor`

	```bash
	npm publish --tag refactor
	```
	
3. [Push](https://git-scm.com/docs/git-push) commits, including tags:

	```bash
	npm run push
	```

# Releases

1. Bump package [version](https://docs.npmjs.com/cli/version) and add git tag:

	```bash
	npm version [patch|minor|major]
	```
	
	> **NOTE:** If the current version is a pre-release all of the above will simply remove the pre-release identifier. For example, if the current version is `2.0.0-3` then `npm version patch` will result in `2.0.0` and not `2.0.1`.

2. [Publish](https://docs.npmjs.com/cli/publish) package:

	```bash
	npm publish
	```
3. [Push](https://git-scm.com/docs/git-push) commits, including tags:

	```bash
	npm run push
	```