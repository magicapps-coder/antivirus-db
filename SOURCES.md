# Sources and licences

The databases in this repository are built from the public sources below. Every source keeps its own licence;
this file is the attribution those licences ask for. The hash values themselves are facts about files; where a
source licenses its list, the licence and copyright notice are reproduced or linked here.

## Signature databases (releases `YYYY.MM.DD`)

| Source | Data | Licence / terms |
|---|---|---|
| [ClamAV](https://www.clamav.net/) (Cisco Talos) main and daily databases | MD5, SHA-1, SHA-256 | GNU GPL v2 — the hash signatures derived from it are distributed under the GPL v2 |
| [Sanesecurity](https://sanesecurity.com/) | MD5, SHA-256 | per the source's terms |
| [ESET malware-ioc](https://github.com/eset/malware-ioc) | MD5, SHA-1, SHA-256 | BSD 2-Clause, © ESET spol. s r.o. |
| [Signature-Base](https://github.com/Neo23x0/signature-base) (Florian Roth) | MD5, SHA-1, SHA-256 | Detection Rule License 1.1 |
| [ThreatView](https://threatview.io/) | MD5, SHA-1 | per the source's terms |
| [MalwareBazaar](https://bazaar.abuse.ch/) and [ThreatFox](https://threatfox.abuse.ch/) (abuse.ch) | SHA-256 | per abuse.ch terms |
| [stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators) | SHA-256 | per the source's terms |
| [Avast COVID-19 IOC](https://github.com/avast/covid-19-ioc) | SHA-256 | per the source's terms |
| [targetedthreats](https://github.com/botherder/targetedthreats) | MD5, SHA-256 | per the source's terms |
| [Palo Alto Networks Unit 42 iocs](https://github.com/pan-unit42/iocs) | SHA-256 | MIT, © 2018 Palo Alto Networks |
| [Avast / Gen Threat Labs ioc](https://github.com/avast/ioc) | SHA-256 | Detection Rule License 1.1, author: Avast / Gen Digital |
| [Cisco Talos IOCs](https://github.com/Cisco-Talos/IOCs) | SHA-256 | CC0 1.0 |
| [Microsoft MSTIC](https://github.com/microsoft/mstic) | SHA-256 | CC BY 4.0, © Microsoft Corporation |
| [PRODAFT malware-ioc](https://github.com/prodaft/malware-ioc) | SHA-256 | MIT, © PRODAFT |
| [WithSecure Labs iocs](https://github.com/WithSecureLabs/iocs) | SHA-256 | BSD 2-Clause, © WithSecure |
| [Volexity threat-intel](https://github.com/volexity/threat-intel) | SHA-256 | BSD 2-Clause, © Volexity |
| [Zscaler ThreatLabz iocs](https://github.com/ThreatLabz/iocs) | SHA-256 | MIT, © Zscaler |
| [Elastic Security Labs releases](https://github.com/elastic/labs-releases) | SHA-256 | Elastic License 2.0, © Elasticsearch B.V. |

Signatures are stored as Bloom filters. The full licence texts are in the linked repositories.

## Link database (`links/`)

| Source | Data | Licence / terms |
|---|---|---|
| [URLhaus](https://urlhaus.abuse.ch/) via the [malware-filter](https://gitlab.com/malware-filter/urlhaus-filter) mirror | domains, URLs | CC0 1.0 |
| [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database) | domains | MIT |
| [CERT Polska warning list](https://cert.pl/en/warning-list/) | domains | free for any use, including commercial |
| [Infoblox threat-intelligence](https://github.com/infobloxopen/threat-intelligence) | domains | CC BY 4.0, © Infoblox |
| [TweetFeed](https://github.com/0xDanielLopez/TweetFeed) | domains, URLs | CC0 1.0 |

Popular sites ([Tranco list](https://tranco-list.eu/)) are removed from the link database to avoid false alarms.
