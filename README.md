# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2027-01-02)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 56 | 100 | critical |
| ES | 5 | 9 | watch |
| DE | 5 | 9 | watch |
| IT | 4 | 7 | watch |
| BR | 3 | 5 | watch |
| JP | 3 | 5 | watch |
| AU | 3 | 5 | watch |
| TW | 3 | 5 | watch |
| CA | 3 | 5 | watch |
| FR | 3 | 5 | watch |
| IN | 3 | 5 | watch |
| KH | 3 | 5 | watch |
| GB | 2 | 4 | watch |
| AT | 2 | 4 | watch |
| NG | 1 | 2 | watch |
| CR | 1 | 2 | watch |
| CZ | 1 | 2 | watch |
| GR | 1 | 2 | watch |
| KR | 1 | 2 | watch |
| CL | 1 | 2 | watch |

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
