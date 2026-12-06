# Asterisk VoIP Lab — Mahdi Shayegan

**Built and documented by Mahdi Shayegan** · [LinkedIn](https://www.linkedin.com/in/mahdishayegan)

I built a small phone system at home to learn how VoIP actually works, from installing the server to looking at the call packets in Wireshark.

```mermaid
flowchart LR
    A["Windows PC<br/>MicroSIP · ext 101"] <-->|SIP + RTP| B["Asterisk 22<br/>Oracle Linux 9 VM"]
    B <-->|SIP + RTP| C["Android phone<br/>Linphone · ext 102"]
```

## What I did

- Set up an Oracle Linux 9 VM in VMware (bridged network, 4 GB RAM, 2 CPUs)
- Built Asterisk 22 LTS from source and ran it as its own limited user
- Set up two extensions, one on my PC and one on my phone, and made calls between them
- Read the SIP messages in the Asterisk log and followed a call from start to finish
- Captured calls with Wireshark and checked the voice quality

## A problem I ran into

After the install, the Asterisk service wouldn't start. The old startup script it came with didn't play well with systemd, so I replaced it with my own systemd service file and it started fine. That file is in the `configs` folder.

## Things I noticed in the captures

- My first call failed with a 404 because the phone hadn't registered yet.
- One call request was bigger than a normal Ethernet packet, so it got split into two pieces.
- No voice packets were lost, but some arrived in pairs. I think that came from my PC being busy running the VM.

## What's in here

| Folder | What it is |
|---|---|
| [`shayegan-wireshark-capture`](shayegan-wireshark-capture) | Screenshots from Wireshark with short notes |
| [`reports`](reports) | [My detailed write-up of one call](reports/Mahdi-Shayegan-SIP-Call-Analysis.pdf), message by message (PDF) |
| [`configs`](configs) | My Asterisk config files (passwords removed) |

## Tools

Oracle Linux 9 · VMware Workstation · Asterisk 22 · MicroSIP · Linphone · Wireshark
