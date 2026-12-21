---
title: "Observing BGP During an RPKI Trust-Anchor Outage: A Practical Analysis"
date: 2026-11-18
draft: false
description: "How an early-published RIPE NCC RPKI trust-anchor certificate affected validation, BGP visibility, and operational lessons for RPKI-ROV."
tags:
  - RPKI
  - BGP
  - RIPE NCC
  - Routing Security
  - RIPE RIS
  - RFC 10097
---

<!--more-->

# Observing BGP During an RPKI Trust-Anchor Outage: A Practical Analysis

## Introduction: A Trust-Anchor Timing Mismatch

On 18 November 2026, a new RIPE NCC RPKI trust-anchor certificate had a validity start of 14:25:43 UTC. It entered the publication process at 14:10:02 UTC, which made the certificate visible to relying parties before it was valid.

Because the trust anchor sits at the root of the RPKI tree, a problem at this level can propagate into validation results and then into observable BGP behavior. This article outlines the incident, the validation context, the measurement method, and the operational lessons.

## Key Points: Validation Failure Propagation and BGP Effects

For other RPKI objects, RFC 9286 defines a failed-fetch fallback. The trust-anchor certificate was the only object in RPKI for which no such behavior was defined. Since it sits at the root of the tree, if something goes wrong, everything under that trust anchor disappears from the validation result.

RFC 10097 was published on 2026-11-18. It defines tiebreaking rules against replay of old certificates and breakage from not-yet-valid certificates. At the time, Routinator had not yet implemented RFC 10097. rpki-client had been patched since version 9.1, released in June 2024.

The BGP analysis used RIPE RIS route-collector feeds and BGP sessions that were stable throughout the day. It did not use RouteViews update files because notification and state-change messages were needed to reconstruct active peers; those message types are not present in RouteViews update files.

During the incident, thousands of additional RPKI-Invalid prefixes suddenly became visible to RIS route collectors. At most, 85 previously Valid prefixes became invisible when they entered the NotFound state.

Some networks encoded RPKI validation state in BGP communities. The source describes a first wave of prefixes losing Valid-state communities and a second wave regaining them, and calls this unnecessary churn while citing RFC 10102.

## Practical Example: Inspecting the Trust Anchor and Reconstructing the BGP View

To inspect the RIPE NCC trust-anchor certificate, the source analysis uses the following OpenSSL command. The source does not specify the environment or OpenSSL version.

```bash
openssl x509 -in ripe-ncc-ta.cer -noout -text
```

The relevant certificate output confirms the validity start:

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 301 (0x12d)
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=ripe-ncc-ta
        Validity
            Not Before: Nov 18 14:25:43 2026 GMT
            Not After : Feb 18 14:25:43 2027 GMT
        Subject: CN=ripe-ncc-ta
```

The Not Before field is Nov 18 14:25:43 2026 GMT. Comparing that with the 14:10:02 UTC publication time shows the pre-valid visibility window.

To reconstruct the BGP view, pair certificate inspection with RIPE RIS data for stable BGP sessions and use notification and state-change information to reconstruct active peers.

## Conclusion: Operational Lessons for RPKI-ROV and BGP

Networks running RPKI-ROV should fail open by accepting both RPKI Valid and NotFound prefixes. They should also avoid storing RPKI validation state in transitive BGP attributes propagated to external neighbors, following RFC 10102.

Operators should track RFC 10097 support in relying-party software to reduce exposure to not-yet-valid or replayed-certificate breakage. The observed BGP effects—thousands of additional visible Invalid prefixes, at most 85 Valid prefixes becoming invisible, and community-induced churn—connect directly to practical monitoring and design choices.

Primary source: [Observing BGP during an RPKI outage | Cloudflare Blog](https://blog.cloudflare.com/bgp-during-rpki-outage/).
