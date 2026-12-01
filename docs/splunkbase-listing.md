# Splunkbase listing: Herd Security Add-on for Splunk

The text and choices for the Splunkbase submission form. The package to upload is `dist/TA-herd-security-1.0.0.tgz`, built by `scripts/build.sh`.

## Choices

| Field | Value |
| --- | --- |
| Hosting | Splunkbase-hosted (the package is uploaded). This cannot be changed after publishing |
| App type | Add-on |
| Name | Herd Security Add-on for Splunk |
| App ID | `TA-herd-security` |
| Version | 1.0.0 |
| Licence | Apache License 2.0 (`LICENSE.txt` in the package) |
| Price | Free |
| Categories | Security, Fraud & Compliance; Utilities |
| CIM | Alerts (5.x) |
| Splunk versions | Splunk Enterprise and Splunk Cloud Platform 9.x and 10.x |
| Support | Developer supported. support@herdsecurity.io |
| Privacy policy | https://app.herdsecurity.io/privacy |
| Documentation | https://herd-security.gitbook.io (Settings > Send events to Splunk) |
| Source | https://github.com/herd-sec/herd-splunk-addon |

Splunk versions: tested on Splunk Enterprise 10.6.2 only. The add-on holds search-time configuration and nothing version-specific, so 9.x is expected to work but was not run.

## Short description

Parses the security and risk events Herd Security sends to a Splunk HTTP Event Collector and maps them to the CIM Alerts data model.

## Description

Herd Security is a human risk platform: phishing simulations, security training, compliance campaigns and oversight of how people and agents use AI. Herd can send its security and risk events to a Splunk HTTP Event Collector (HEC) as they happen.

This add-on gives those events fields. It holds search-time knowledge only: field extractions, CIM mapping, event types and tags. It has no inputs, no scripts and no index definitions, and it never calls Herd.

What it parses:

- `herd:security:event`: phishing simulation results, training outcomes, compliance attestations, identity posture findings, SIEM alerts and AI findings. Events where a person did something risky (`outcome=negative`) are tagged for the CIM Alerts data model, with `severity`, `signature`, `signature_id`, `user` and `id` set.
- `herd:points:earned`: one event per points award. Opt-in in Herd.
- `herd:ai:correction`: one event per rule decision on an AI tool or agent's tool call. Opt-in in Herd. It never carries prompt text.
- `herd:test`: the test event Herd sends from "Send test event".

Herd retries a failed delivery, so the same event can arrive more than once. Every event carries a stable `eventId`; deduplicate with `| dedup eventId`.

## Setup

1. Install this add-on on your search heads, and on the heavy forwarders or indexers if HEC runs there.
2. Create a HEC token (Settings > Data inputs > HTTP Event Collector) with an index of your choice. Leave the source type unset: Herd sets it on each event.
3. In Herd, open Settings > Integrations > SIEM / DLP Webhooks > Outbound Event Delivery, choose "Splunk HTTP Event Collector (HEC)", and enter the HEC URL (ending `/services/collector/event`), the token and the index.
4. Press "Send test event" in Herd, then search `sourcetype="herd:test"`.

## Release notes, 1.0.0

First release: field extractions, CIM Alerts mapping and event types for the `herd:security:event`, `herd:points:earned` and `herd:ai:correction` source types.

## Screenshots to attach

Splunkbase asks for at least one. Take them in a Splunk with the add-on installed and the samples in `tests/samples/` posted:

1. A search of `sourcetype="herd:security:event"` with the extracted fields in the sidebar.
2. `tag=alert | table _time user signature severity signature_id` showing the CIM fields.
3. Herd's Outbound Event Delivery form with the Splunk format chosen.
