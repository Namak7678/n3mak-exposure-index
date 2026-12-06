# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2026-12-06)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 429 | 100 | critical |
| GB | 75 | 17 | watch |
| CA | 49 | 11 | watch |
| DE | 41 | 10 | watch |
| IT | 22 | 5 | watch |
| IN | 21 | 5 | watch |
| ES | 18 | 4 | watch |
| BR | 16 | 4 | watch |
| MX | 14 | 3 | watch |
| JP | 13 | 3 | watch |
| FR | 11 | 3 | watch |
| AU | 11 | 3 | watch |
| CH | 11 | 3 | watch |
| AR | 9 | 2 | watch |
| CO | 8 | 2 | watch |
| PH | 8 | 2 | watch |
| MY | 7 | 2 | watch |
| SG | 6 | 1 | watch |
| TH | 6 | 1 | watch |
| AE | 6 | 1 | watch |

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
