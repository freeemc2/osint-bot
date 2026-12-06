# osint-bot

Standing desk for open-source intelligence. This repository is the brief for that desk: what it is allowed to do, where the public catalogs live, and how to build the tools that are actually software.

OSINT means intelligence from information that is already public, or that you are allowed to see. It is not unauthorized access, stolen credentials, or pretexting.

This repo does not vendor other people's link lists. Those lists keep their own licenses. We point at them.

## The desk

The agent brief is [AGENTS.md](AGENTS.md). Point any assistant at this repository and it works this desk only: public sources, a defined question, a second source before a claim, and a written record of what was not found.

Out of scope: locating a private person, a home, a phone, or a daily routine. Active scans run only against systems the operator owns or is authorized to assess.

## Catalogs

| Catalog | What it is | Where |
|---|---|---|
| awesome-osint | ~1,400 links, CC BY-SA 4.0 | https://github.com/jivoi/awesome-osint |
| OSINT Framework | Clickable tree, MIT, data in `public/arf.json` | https://osintframework.com and https://github.com/lockfale/OSINT-Framework |
| Bellingcat toolkit | Curated writeups, mostly free tools | https://bellingcat.gitbook.io/toolkit and https://github.com/bellingcat/toolkit |
| IntelTechniques tools | Browser query builders, not a code repo | https://inteltechniques.com/tools/ |

Full source index: [SOURCES.md](SOURCES.md).

## Build the tools that are software

Run these only on systems you own or are authorized to assess.

### theHarvester (GPL-2.0)

Public emails, hosts, and names for a domain. Python 3.12+.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/laramies/theHarvester
cd theHarvester
uv sync
uv run theHarvester -h
```

Kali: `sudo apt install theharvester`. macOS: `brew install theharvester`.

### SpiderFoot (MIT)

Local web UI. The open-source line is old (tagged v4.0, April 2022). The hosted SpiderFoot HX product is separate and is not this repo.

```bash
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
pip3 install -r requirements.txt
python3 ./sf.py -l 127.0.0.1:5001
```

Open `http://127.0.0.1:5001`. Prefer the passive module set when the scan must not touch the target.

### recon-ng (GPL-3.0)

https://github.com/lanmaster53/recon-ng

Kali package name: `recon-ng`.

### Sherlock (MIT) and WhatsMyName (CC BY-SA 4.0)

```bash
pipx install sherlock-project
```

Source: https://github.com/sherlock-project/sherlock

The site list many username tools share is https://github.com/WebBreacher/WhatsMyName (`wmn-data.json`).

### Not open source

Maltego Community Edition is a free desktop client from https://www.maltego.com/downloads/. It is not an open-source repo. SDKs live under https://github.com/MaltegoTech.

ExifTool (image metadata) is Perl: https://exiftool.org/

Kali and BlackArch already ship theHarvester, SpiderFoot, recon-ng, and Sherlock. A dedicated machine is usually an install of one of those, not a from-scratch OSINT distribution.

## License

Original notes in this repository are [MIT](LICENSE). Upstream catalogs and tools keep their own licenses. Do not copy the awesome-osint README into this repo without keeping CC BY-SA 4.0 on that copy.
