# Troubleshooting GitHub package firewall

> [!NOTE]
> This feature is currently in public preview and is subject to change.


## A package still installs after a policy change

Package managers and registry proxies can reuse previously downloaded packages from their local caches. If no new request reaches GitHub package firewall, the firewall cannot evaluate the package against your updated policy. This can let a package install after you change a policy or remove an exception.

### Check the local package cache

**Check:** Does the package still download with an empty or disabled cache, in a separate test environment, through the same firewall endpoint?

1. Note the exact package name and version, including the scope for scoped npm packages. Check whether the enterprise's policy or an exception allows that version.
1. In a temporary project outside the original one, configure your package manager to use the same enterprise's GitHub package firewall endpoint and authentication. For npm, include default and scope-specific registry settings. Keep the original project and lockfile unchanged, and do not clear a shared cache. See [Protecting Endpoints With Package Firewall](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/protecting-endpoints-with-package-firewall#configuring-endpoints-to-use-the-package-firewall).
1. Download the exact version without using the existing cache. Replace `PACKAGE-NAME` and `EXACT-VERSION` with the package name and version, and `EMPTY-DIRECTORY` with the path to a new, empty directory.

   For npm, use the empty directory as the cache. The `--ignore-scripts` option prevents package lifecycle scripts from running.

   ```shell
   npm install PACKAGE-NAME@EXACT-VERSION \
     --cache EMPTY-DIRECTORY --ignore-scripts
   ```

   For pip:

   ```shell
   pip download PACKAGE-NAME==EXACT-VERSION \
     --no-deps --no-cache-dir --only-binary=:all: \
     --dest EMPTY-DIRECTORY
   ```

   For uv:

   ```shell
   uv pip install PACKAGE-NAME==EXACT-VERSION \
     --no-deps --no-cache --no-build --target EMPTY-DIRECTORY
   ```

   For Poetry, add the `--no-cache` option to Poetry commands.

   If no compatible wheel is available, pip and uv fail even when the firewall allows the package.

1. Compare the result with the original project:
   * If the firewall blocks the test, check the original project's installed packages, cache, package sources, and lockfile for differences. The blocked test alone does not identify which difference allowed the original installation.
   * If the test succeeds, verify that requests for that version reached the same enterprise's firewall endpoint, then recheck the policy and exceptions. Do not assume the package manager used cached content.

### Artifactory caching

> [!NOTE]
> This guidance applies only to the experimental Artifactory integration for npm packages. Even with an empty local npm cache, Artifactory can serve cached content without sending a new request through the firewall.

If npm retrieves the package from Artifactory, check whether Artifactory served cached content. Also check that the virtual npm repository uses the firewall-backed remote and does not include a remote that retrieves the package directly from the public npm registry. See [Protecting Endpoints With Package Firewall](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/protecting-endpoints-with-package-firewall#configuring-artifactory).
