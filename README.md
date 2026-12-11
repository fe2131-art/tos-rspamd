# rspamd for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rspamd 4.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/rspamd/rspamd
Help / documentation: https://github.com/rspamd/rspamd
Publisher: fe2131-art

## Package contents

The submitted package (`rspamd-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rspamd-fe2131art.lang`, `rspamd-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: scanning queries external DNS blocklists (Spamhaus zen.spamhaus.org, SURBL multi.surbl.org, URIBL multi.uribl.com, Mailspike, SenderScore, SpamEatingMonkey, DNSWL, blocklist.de), resolves SPF, DKIM, DMARC and ARC records in DNS, downloads rule maps from maps.rspamd.com and sa-update.surbl.org, and sends message fuzzy hashes to the rspamd.com fuzzy storage. Only hashes and DNS queries leave the NAS, not message bodies; disable those modules in data/etc/local.d if unwanted. No analytics or telemetry. No fixed default credentials: a random controller password is generated on first start into data/config/initial-credentials.txt in the app data folder and the localhost password bypass is cleared. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: scanning queries external DNS blocklists (Spamhaus zen.spamhaus.org, SURBL multi.surbl.org, URIBL multi.uribl.com, Mailspike, SenderScore, SpamEatingMonkey, DNSWL, blocklist.de), resolves SPF, DKIM, DMARC and ARC records in DNS, downloads rule maps from maps.rspamd.com and sa-update.surbl.org, and sends message fuzzy hashes to the rspamd.com fuzzy storage. Only hashes and DNS queries leave the NAS, not message bodies; disable those modules in data/etc/local.d if unwanted. No analytics or telemetry. No fixed default credentials: a random controller password is generated on first start into data/config/initial-credentials.txt in the app data folder and the localhost password bypass is cleared. Plain HTTP, trusted LAN only, never expose it to the internet.
