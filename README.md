# Kee Arabic Search

A plugin for [KeePass](https://keepass.info/) 2.x that finds entries with Arabic titles, however the word was typed.

![The search window: "kahraba" finds the electricity bill, whose title is in Arabic](docs/search.png)

KeePass compares letters one by one, so الأهلى and الأهلي are two different words to it. This plugin adds one window under **Tools**, or Ctrl+Shift+A, where they are the same.

| You type | It finds |
|---|---|
| `الاهلى` | البنك الأهلي: one spelling for hamza, teh marbuta, alef maksura, vowel signs, tatweel and Arabic digits |
| `hgfk;` | البنك: the word you meant, with the keyboard still in English. The other way round works too |
| `kahraba`, `madrasa`, `7esab` | الكهرباء, المدرسة, حساب: Arabic in Latin letters (Franco, Arabizi) |

It searches titles, user names, web addresses, notes, tags, group names and your own fields.

## Install

1. Download `KeeArabicSearch.plgx` from the [latest release](https://github.com/arabybot/kee-arabic-search/releases/latest).
2. In KeePass, open **Tools > Plugins > Open Folder** and put the file there.
3. Start KeePass again.

`KeeArabicSearch.dll` from the same release does the same job and is already compiled. Take one of the two files, not both.

It is made for Windows with KeePass 2.x, and was tried with 2.62. Nobody has tried it with Mono on Linux or macOS yet.

## Your passwords

- Passwords are left out of the search, and so is every field of your own that you marked as protected.
- Nothing is sent anywhere and nothing is written to the database. The plugin has no network code. KeePass itself reads a small file with the newest version number when *you* use **Help > Check for Updates**.
- The window closes when KeePass locks the database.

## How Franco is read

The Arabic word is already in your database, so the plugin does not guess what you meant. It asks whether the Latin letters can spell the Arabic word, using the letter tables of ArabyBot's [Franco converter](https://arabybot.com/tools/franco-to-arabic). `masraf`, `massraf` and `masraaf` all spell مصرف.

## Build and test

`test\run.ps1` downloads the official KeePass, builds both packages with the C# compiler that comes with Windows, and opens the search window inside KeePass with a sample database, in English and in Arabic. GitHub runs the same script for every change.

`src/FrancoTable.cs` is made by `tools/franco-table.js`.

MIT licence. Made by [ArabyBot](https://arabybot.com/tools/keepass-arabic-search). Questions: support@arabybot.com
