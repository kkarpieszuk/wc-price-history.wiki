# Releasing a new version on WordPress.org

The release process is automated via GitHub Actions. When code is pushed to the `deploy` branch, the workflow automatically:

1. Reads the version number from `Stable tag` in `readme.txt`
2. Replaces `{VERSION}` and `{VERSION_ALWAYS_TOP}` placeholders
3. Installs production Composer dependencies
4. Generates the POT file for translations
5. Deploys to WordPress.org SVN (trunk + tag)
6. Creates a GitHub Release with a zip file

## Steps to release

### 1. Prepare the `develop` branch

- Update `Stable tag` in `readme.txt` to the new version number
- Update the Changelog section in `readme.txt`
- Update `Tested up to` if needed
- Run `./.scripts/replace-version.sh` to replace `{VERSION}` placeholders and commit the result
- Ensure all changes are committed and pushed to `develop`

### 2. Deploy

Merge or push `develop` to the `deploy` branch:

```bash
git checkout deploy
git merge develop
git push origin deploy
```

The GitHub Actions workflow (`deploy-to-wporg.yml`) handles everything else automatically.

### 3. Verify

- Check the [WordPress.org plugin page](https://pl.wordpress.org/plugins/wc-price-history/) for the new version
- Check [GitHub Releases](https://github.com/kkarpieszuk/wc-price-history/releases) for the new release and zip
- Download the zip and test on a WordPress installation

### 4. Post-release

- Visit the support forum and inform users waiting for the release
- Check [translations](https://translate.wordpress.org/projects/wp-plugins/wc-price-history/)

## Required GitHub Secrets

These must be configured in the repository Settings > Secrets and variables > Actions:

- `SVN_USERNAME` — WordPress.org SVN username
- `SVN_PASSWORD` — WordPress.org SVN password

## Legacy process

The previous manual process using `wc_price_update_svn_trunk` bash function and local SVN checkout is no longer needed. The `.scripts/build.sh` script remains available for local builds if needed.
