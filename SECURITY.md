# Security policy

## Reporting a vulnerability

Please report security problems privately, not in a public issue or pull request:

**[Report a vulnerability](https://github.com/evangress/wazuh-unifi-rules/security/advisories/new)** (GitHub, **Security** tab → **Report a vulnerability**)

Please include:

- the release or commit you use, and your Wazuh and UniFi Network versions
- a log line that shows the problem, and the `wazuh-logtest` output for it
- what an attacker gains, for example a missed alert or a wrong address in one

**Anonymize every log line first.** Replace hostnames, client and device names, MAC addresses, IPs and ISP names, and remove passwords and device auth keys.

This is a small project maintained in spare time. Reports are handled as time allows, and there is no bug bounty. Please give a fix a reasonable chance to be released before you publish details. You will be credited in the advisory if you want to be.

If you are not sure whether the problem is in the decoder or the rules, report it in either repository.

## Supported versions

| Version | Security fixes |
|---|---|
| [Latest release](https://github.com/evangress/wazuh-unifi-rules/releases/latest) (Wazuh 4.14) | Yes |
| Older releases | No, please upgrade |

The rules for Wazuh 5.0 are in the [decoder repository](https://github.com/evangress/wazuh-unifi-decoder/security/policy).

## What counts as a vulnerability

- Text an attacker controls, such as a client or network name, that suppresses an alert or lowers its level
- A security event (IDS/IPS, honeypot, admin login, firewall change) that silently gives no alert, although the decoder reads it correctly
- A rule that stops Wazuh's analysis engine, or that breaks alerts from other rules
- Installation or configuration advice in this repository that leaves a Wazuh manager exposed

These are known limits, not vulnerabilities:

- Plain syslog has no sender check, so anyone who can reach the listener can forge a complete event. The README shows how to [accept events only from your UniFi console](README.md#accept-events-only-from-your-unifi-console).
- Active response on `srcip` can block the wrong address. Read [what an address in an alert is worth](https://github.com/evangress/wazuh-unifi-decoder#what-an-address-in-an-alert-is-worth) first.
- Client connect, disconnect and roam events are stored at level 2 and do not alert, on purpose.

A missing rule for a new event, or a level you disagree with, is an ordinary bug: please open an [issue](https://github.com/evangress/wazuh-unifi-rules/issues).

## Problems in other projects

- **Wazuh itself:** see [Wazuh's security policy](https://github.com/wazuh/wazuh/security/policy).
- **UniFi devices or software:** report to Ubiquiti through [HackerOne](https://hackerone.com/ui) or security@ui.com.
