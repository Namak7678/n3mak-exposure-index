# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2026-12-07)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 440 | 100 | critical |
| GB | 80 | 18 | watch |
| CA | 50 | 11 | watch |
| DE | 41 | 9 | watch |
| IT | 22 | 5 | watch |
| IN | 22 | 5 | watch |
| ES | 19 | 4 | watch |
| BR | 16 | 4 | watch |
| AU | 14 | 3 | watch |
| MX | 14 | 3 | watch |
| JP | 14 | 3 | watch |
| CH | 12 | 3 | watch |
| FR | 11 | 3 | watch |
| AR | 10 | 2 | watch |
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
