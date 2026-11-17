# SecCollection

Welcome to the `SecCollection` repository, a one-stop destination for high-quality cybersecurity lists.

## Overview

This repository aims to provide a consolidated, sorted, and high-quality cybersecurity collection from various security lists, covering different aspects of security, like CMS lists, exploits, password lists, and wordlists in different languages.

This collection is geared towards professionals, researchers, and enthusiasts in the cybersecurity domain, providing them with a comprehensive set of resources to bolster their security posture and expand their arsenal of resources.

## Collections

| Folder | Contents |
| --- | --- |
| `Discovery-and-Fuzzing/` | Content discovery and fuzzing lists. `Mixed/` holds general-purpose lists (including the `Directories/` set), `CMS-and-software/` has one folder per product, `Specific-types/` is grouped by technology (PHP, ASP, JSP, API, ...), plus `Specific-extensions/`, `Specific-language/`, `Parameters/` and `Other/`. |
| `Exploiting/` | Payload lists per attack class: `XSS/`, `SQL-injection/`, `Command-injection/`, `Template-injection/`, `LFI/`, `Path-traversal/`, `SSRF/`, `XML-and-XXE/`, `File-upload/`, `Open-redirect/`, `JSONP/`, `Bypass/`, `Stressing/` and `Other/`. |
| `Passwords/` | `Common-and-top/`, `Default-Credentials/`, `Services/` (SSH, RDP, databases, routers, ...), `Wifi/`, `Webshells/`, `Corporate/`, `Specific-language/`, `Malware-and-honeypots/`, `Dumps/` (including `Leaked-databases/`) and `Other/`. |
| `Usernames/` | `Common/`, `Default/`, `Names/` and `Statistically-Likely/`. |
| `Subdomains/` | Grouped by size: `Small/` (under 10k lines), `Medium/` (10k to 500k) and `Large/` (over 500k), plus `Vhosts/`, `Scraped/` (lists harvested from certificate logs and websites) and `Other/`. |
| `Wordlists/` | Dictionaries for about 60 languages, from English, Dutch, French, German and Russian to Arabic, Chinese, Japanese, Korean, Greek, Finnish, Hindi, Vietnamese and more. |
| `Other/` | Miscellaneous resources: `Web/` (user agents, HTTP protocol), `Infrastructure/`, `SQLmap/`, `Security-Question-Answers/` and `Miscellaneous/`. |

## Conventions

- Folder and file names contain no spaces, so paths can be used on the command line without quoting. The only exception is `Exploiting/File-upload/`, where the unusual file names are the payload.
- When several different lists share a name, the variants carry their line count as a suffix, for example `common.txt`, `common-949.txt` and `common-4613.txt`, or `xss-22k.txt`.
- Text lists use Unix line endings.
- `Passwords/Dumps/rockyou.txt` and `rockyou-2.txt` are two halves of one list, split to stay under GitHub's 100 MB file limit. Concatenate them to get the full list.
- Lists hold entries only: comment and metadata headers (`# ...`) have been stripped.

## Contributing

All contributions that help improve the quality and diversity of the lists in this repository are welcome. Feel free to open a pull request with your contributions.
