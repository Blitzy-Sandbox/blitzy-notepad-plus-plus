# What is Notepad++ ?

Notepad++ is a free (free as in both "free speech" and "free beer") source code editor and Notepad replacement that supports several programming languages and natural languages. It runs in the MS Windows environment, and its use is governed by the [GPL License](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/LICENSE).

See the [Notepad++ official site](https://notepad-plus-plus.org/) for more information.

## Notepad++ GPG Release Key

Since the release of version 7.6.5, Notepad++ is signed using GPG with the following key:

- **Signer:** Notepad++
- **E-mail:** don.h@free.fr
- **Key ID:** 0x8D84F46E
- **Key fingerprint:** 14BC E436 2749 B2B5 1F8C 7122 6C42 9F1D 8D84 F46E
- **Key type:** RSA 4096/4096
- **Created:** 2019-03-11
- **Expires:** 2027-03-13

The public key is published at [`nppGpgPub.asc`](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/nppGpgPub.asc).

## Supported OS

All Windows systems still supported by Microsoft are supported by Notepad++. The condensed support matrix below summarizes the current status; for the full history of every Windows generation, see the upstream [Supported systems information](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/SUPPORTED_SYSTEM.md).

| OS | Last version that can be run | Supported by the Notepad++ team |
|---|---|---|
| **Windows 11** | current version | Yes |
| **Windows 10** | current version | Yes |
| **Windows 8.1** | current version | Yes |
| **Windows 8** | current version | No |
| **Windows 7** | current version | No |
| **Windows XP** | v7.9.2 | No |

Older releases (Windows Vista / Server 2008 and earlier) can run only specific legacy builds and are no longer supported. A bug present on an unsupported OS but not on a supported one will not be triaged by the team.

## Contribution

Contributions are welcome. Please be mindful of the project's [Contribution Rules](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/CONTRIBUTING.md) — they cover how to file issues (search first, disable plugins, fill the issue template, attach debug info from `?> Debug Info...`), and how to structure pull requests (one feature or fix per PR, single squash-ready commit, respect the existing C++ coding style, base on the latest `master`, and test before opening).

See also the [Notepad++ Contributors graph](https://github.com/notepad-plus-plus/notepad-plus-plus/graphs/contributors).
