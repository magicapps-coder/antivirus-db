# antivirus-db

Malware signature and malicious-link databases, updated automatically.

## Signature databases (Releases)

- Each release tag is a date (`2026.11.02`) and contains `manifest.json` and three Bloom-filter files:
  `sig-md5.bin`, `sig-sha1.bin`, `sig-sha256.bin`. The manifest lists every file with its size and SHA-256.
- `releases/latest` is always the newest signature database. Older releases are kept.

## Link database (`links/`)

- `links/link-domains.bin`, `links/link-urls.bin`, `links/links-manifest.json`: dangerous sites and links,
  built from URLhaus (malware-filter mirror, CC0), Phishing.Database (MIT), the CERT Polska warning list, Infoblox (CC BY 4.0) and TweetFeed (CC0).
- Every changed link database is also published as a release `links-<version>` (not marked latest).

## Other files

- `safe_packages.json`: package names and prefixes that are known to be safe.
- [SOURCES.md](SOURCES.md): where the data comes from and the licences of the sources.
- [HISTORY.md](HISTORY.md): every published database with its date, version, size and a download link, newest first.
