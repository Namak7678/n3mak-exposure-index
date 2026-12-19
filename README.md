# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2026-12-19)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 680 | 100 | critical |
| GB | 130 | 19 | watch |
| CA | 76 | 11 | watch |
| DE | 69 | 10 | watch |
| CH | 40 | 6 | watch |
| IT | 37 | 5 | watch |
| BR | 32 | 5 | watch |
| AU | 30 | 4 | watch |
| IN | 30 | 4 | watch |
| ES | 24 | 4 | watch |
| FR | 23 | 3 | watch |
| MX | 22 | 3 | watch |
| AE | 21 | 3 | watch |
| JP | 16 | 2 | watch |
| PH | 14 | 2 | watch |
| TR | 12 | 2 | watch |
| RU | 12 | 2 | watch |
| TH | 11 | 2 | watch |
| CO | 10 | 1 | watch |
| SG | 10 | 1 | watch |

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
