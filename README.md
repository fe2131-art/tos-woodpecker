# woodpecker for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for woodpecker v3.21.0,
packaged unmodified from the official upstream Docker image.
Official site: https://woodpecker-ci.org
Help / documentation: https://github.com/woodpecker-ci/woodpecker
Publisher: fe2131-art

## Package contents

The submitted package (`woodpecker-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `woodpecker-fe2131art.lang`, `woodpecker-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: Woodpecker has no local accounts and no default credential; users log in through a forge (GitHub as packaged, or GitLab, Gitea, Forgejo or Bitbucket if reconfigured) with OAuth2, so login redirects the browser to that forge (github.com OAuth as packaged) and the server then talks to the forge API for user, repository and webhook data and reports pipeline status back. Nobody can log in until the administrator registers a forge OAuth app, creates the .github_client and .github_secret files in the data folder and sets WOODPECKER_HOST and WOODPECKER_ADMIN. This is the server only: pipeline steps run on a separate Woodpecker agent that is not included, and the agent gRPC port 9000 is not published. Registration is closed, the version check is disabled, and there is no analytics or telemetry. Plain HTTP, trusted LAN only, never expose it directly to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: Woodpecker has no local accounts and no default credential; users log in through a forge (GitHub as packaged, or GitLab, Gitea, Forgejo or Bitbucket if reconfigured) with OAuth2, so login redirects the browser to that forge (github.com OAuth as packaged) and the server then talks to the forge API for user, repository and webhook data and reports pipeline status back. Nobody can log in until the administrator registers a forge OAuth app, creates the .github_client and .github_secret files in the data folder and sets WOODPECKER_HOST and WOODPECKER_ADMIN. This is the server only: pipeline steps run on a separate Woodpecker agent that is not included, and the agent gRPC port 9000 is not published. Registration is closed, the version check is disabled, and there is no analytics or telemetry. Plain HTTP, trusted LAN only, never expose it directly to the internet.
