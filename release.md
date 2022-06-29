Follow the steps below to release a new version of the extension:
0. Make sure all the dependencies have been installed. Run `./configure.sh` and
`npm install` in the terminal if they are not.
1. (optional) Update the extension version in `package.json`.
2. (optional) Run `npx vsce package` to package the extension and its
dependencies.
3. Run `npx vsce publish <major/minor/patch>` to increment the extension
version, package the extension, and publish it to the store.
