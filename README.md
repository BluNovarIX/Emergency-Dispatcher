# Emergency Dispatcher

Browser-based emergency services dispatch game.

## Development branches

- **`main`** is the production branch. Keep it stable and only merge changes here after testing.
- **`Test`** is the development/staging branch. New features, fixes and experiments should be committed here first.

## Release process

1. Make and test changes on `Test`.
2. Compare `Test` with `main` and review the changes.
3. Open a pull request from `Test` into `main`.
4. Merge only when the test version is approved.

Useful links:

- [Production game source](https://github.com/BluNovarIX/Emergency-Dispatcher/tree/main)
- [Test branch](https://github.com/BluNovarIX/Emergency-Dispatcher/tree/Test)
- [Compare Test with main](https://github.com/BluNovarIX/Emergency-Dispatcher/compare/main...Test)
- [Prepare a release pull request](https://github.com/BluNovarIX/Emergency-Dispatcher/compare/main...Test?expand=1)

A branch source page is not itself a playable website. Test hosting must be configured separately from production so test deployments cannot replace the live game.
