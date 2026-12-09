---
title: How to release a new PrestaShop version
menuTitle: Releasing a new PS version
aliases:
  - /maintainers-guide/releasing-prestashop/
  - /maintainers-guide/releasing-prestashop/preliminary-tasks/
  - /maintainers-guide/releasing-prestashop/create-build/
  - /maintainers-guide/releasing-prestashop/create-version-branch/
  - /maintainers-guide/releasing-prestashop/release-publicly/
  - /maintainers-guide/releasing-prestashop/final-steps/
  - /maintainers-guide/processes/release/prestashop/preliminary-tasks/
  - /maintainers-guide/processes/release/prestashop/create-build/
  - /maintainers-guide/processes/release/prestashop/create-version-branch/
  - /maintainers-guide/processes/release/prestashop/release-publicly/
  - /maintainers-guide/processes/release/prestashop/final-steps/
  - /maintainers-guide/processes/release/prestashop/security/
---

# How to release a new PrestaShop version

New PrestaShop versions are released **exclusively by PrestaShop SA**.

The release is orchestrated through **Release Manager**, an internal tool that automates and coordinates a long, multi-step process. Many of these steps require access to internal parts of the PrestaShop infrastructure, so they cannot be performed by maintainers or contributors outside the company. For this reason, the step-by-step release documentation previously published here is no longer maintained.

## What a release involves

A release covers much more than tagging the code on GitHub. Among other things, it includes:

- Freezing the version branch, updating the version number, the changelog and the contributors list.
- Updating the translation catalogue on Crowdin.
- Merging security fixes that were prepared privately, and publishing the related security advisories.
- Building the ZIP packages and submitting them to the QA team for validation.
- Tagging the version and publishing the GitHub release.
- Registering the version on the PrestaShop Addons Marketplace and updating the compatibility of native modules.
- Updating the [Distribution API][distribution-api], so that Update Assistant and existing shops are aware of the new version.
- Publishing the [Docker images][docker-hub].
- Announcing the release.

## Types of releases

- **Major and minor releases** (for example 9.1.0, 9.2.0) ship new features and improvements, and may go through beta and release candidate phases.
- **Patch releases** (for example 9.1.1) ship bug fixes from the patch branch (for example `9.1.x`).
- **Security patch releases** ship only the fixes for major security issues. They are built from the latest released tag rather than from the patch branch, so they stay small and easy to apply. See for example [PrestaShop 9.2.1][9.2.1].

## How maintainers and contributors can help

Even if the release itself is handled by PrestaShop SA, the community plays a key role in its quality:

- **Follow the project progress.** Pull requests merged for a version are assigned to its [milestone][github-milestones], and releases are announced on the [PrestaShop Project blog][build-blog].
- **Test pre-releases.** Beta and release candidate versions are published so that the community can test them before the final release.
- **Report issues** on [GitHub][github-issues], and report vulnerabilities through the [security policy][security-policy] instead of public issues.
- **Contribute fixes** to the relevant branch, following the [contribution guidelines][contribution-guidelines].

## Build your own package

If you need a ZIP archive of PrestaShop built from the sources (for example to create your own distribution), use the [Release Creator script][release-creator-readme] shipped with the PrestaShop sources. From the root of your clone, run:

```shell
php tools/build/CreateRelease.php --version="9.2.1"
```

The script builds the package from the files tracked by Git in your workspace, and creates a ZIP archive and an XML file with the checksums of every file in `tools/build/releases`. See the [Release Creator documentation][release-creator-readme] for all available options.

[distribution-api]: https://github.com/PrestaShop/distribution-api
[docker-hub]: https://hub.docker.com/r/prestashop/prestashop/
[9.2.1]: https://github.com/PrestaShop/PrestaShop/compare/9.2.0...9.2.1
[github-milestones]: https://github.com/PrestaShop/PrestaShop/milestones
[github-issues]: https://github.com/PrestaShop/PrestaShop/issues
[build-blog]: https://build.prestashop-project.org/
[security-policy]: https://github.com/PrestaShop/PrestaShop/security/policy
[contribution-guidelines]: {{< devdocs "contribute/contribution-guidelines/" >}}
[release-creator-readme]: https://github.com/PrestaShop/PrestaShop/blob/develop/tools/build/README.md
