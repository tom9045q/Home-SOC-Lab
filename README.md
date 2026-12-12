# Home SOC Lab

A home lab built around Wazuh SIEM (security information and event management), used to practice detection, alert triage, and writing up investigations like a real SOC analyst would.

## Why I built this

Reading about alerts only gets you so far. I wanted to run a SIEM myself: install it, watch real alerts come in, figure out which ones are noise and which ones matter, and document it properly. So I put Wazuh on my own server, attacked it, and wrote up what I found.

## Investigations

| Write-up | What happened | Result |
|---|---|---|
| [SSH brute force attack](03-attack-simulation/README.md) | I ran Hydra against my own server over SSH and investigated the alerts in Wazuh: rules that fired, source IP, MITRE ATT&CK mapping, containment and lessons learned. | Detected within seconds, attack failed |
| [Rootcheck "trojaned binary" alert](02-detections/rootcheck-false-positive-merged-usr.md) | Wazuh flagged 26 core system binaries as trojaned. I verified them with `debsums` and `dpkg -V` and traced it to an outdated signature that misreads Ubuntu's merged /usr layout. | False positive, root cause found |

## Environment

- **Target / SIEM host:** Ubuntu Server 24.04 (hostname d01), Wazuh 4.14.5 all-in-one (manager, indexer, dashboard)
- **Attacker:** Windows 11 PC running WSL2 (Ubuntu) on the same home network
- **Network:** home LAN only, no external exposure

Full setup notes are in [01-lab-architecture](01-lab-architecture/Setup.md).

## What I practiced

- Reading a baseline first so I know what normal looks like
- Telling signal from noise (one failed login vs. 131 in a burst from one IP)
- Verifying an alert before trusting it, instead of assuming the worst
- Mapping activity to MITRE ATT&CK (T1110 Brute Force)
- Writing it up as an incident report: environment, detection, investigation, response, lessons learned

## What's next

- Add a Windows endpoint with Sysmon and a Wazuh agent so the lab sees more than one host
- Tune rule 510 so the merged /usr false positive stops firing
- More attack simulations, each one paired with the detection that should catch it

## Repo layout

- `01-lab-architecture` - setup notes, specs, network layout
- `02-detections` - write-ups of alerts I investigated
- `03-attack-simulation` - attacks I ran against the lab and the investigation that followed
