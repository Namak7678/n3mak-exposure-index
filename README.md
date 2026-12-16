# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2026-12-16)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 603 | 100 | critical |
| GB | 112 | 19 | watch |
| CA | 73 | 12 | watch |
| DE | 65 | 11 | watch |
| CH | 37 | 6 | watch |
| IT | 35 | 6 | watch |
| IN | 28 | 5 | watch |
| AU | 24 | 4 | watch |
| BR | 23 | 4 | watch |
| ES | 21 | 3 | watch |
| FR | 20 | 3 | watch |
| MX | 20 | 3 | watch |
| AE | 16 | 3 | watch |
| JP | 16 | 3 | watch |
| PH | 12 | 2 | watch |
| TR | 11 | 2 | watch |
| RU | 11 | 2 | watch |
| TH | 11 | 2 | watch |
| KR | 10 | 2 | watch |
| AR | 10 | 2 | watch |

The index scales the country with the largest share of published victims in the window to 100.

## Use it

    curl -s https://n3mak-bot-n7dx.onrender.com/api/index

Badge for any country, updates itself:

    <img src="https://n3mak-bot-n7dx.onrender.com/badge/NL.svg" height="26" alt="NL exposure index">

## What this is not

It counts only companies the groups published themselves, so quiet incidents are invisible. It is not a
penetration test, it never claims a breach, and it does not probe any network.

## Licence

Data may be reused with attribution to "N3mak Exposure Index".
