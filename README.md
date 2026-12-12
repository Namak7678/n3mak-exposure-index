# N3mak Exposure Index

A daily dataset of companies that ransomware groups published on their own leak sites, counted per country.
Rebuilt every six hours by an autonomous agent. Free to use with attribution.

**Live board:** https://namak7678.github.io/n3mak-radar/
**Press and method:** https://namak7678.github.io/n3mak-radar/press.html
**Machine readable:** https://n3mak-bot-n7dx.onrender.com/api/index

## Current reading (2026-12-12)

| Country | Published victims | Index | Level |
|---|---|---|---|
| US | 541 | 100 | critical |
| GB | 108 | 20 | watch |
| CA | 67 | 12 | watch |
| DE | 60 | 11 | watch |
| IT | 30 | 6 | watch |
| CH | 27 | 5 | watch |
| IN | 24 | 4 | watch |
| AU | 23 | 4 | watch |
| BR | 21 | 4 | watch |
| ES | 20 | 4 | watch |
| MX | 17 | 3 | watch |
| JP | 15 | 3 | watch |
| FR | 14 | 3 | watch |
| TR | 11 | 2 | watch |
| PH | 10 | 2 | watch |
| AE | 10 | 2 | watch |
| AR | 10 | 2 | watch |
| TH | 10 | 2 | watch |
| CO | 9 | 2 | watch |
| SG | 9 | 2 | watch |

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
