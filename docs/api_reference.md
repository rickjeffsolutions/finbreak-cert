# FinBreak Cert — REST API Reference

**Version:** 2.3.1 (last updated June 2026, someone bump the changelog pls)
**Base URL:** `https://api.finbreak.io/v2`

> NOTE: v1 is still technically live but Rodrigo said we're deprecating it end of Q3. Don't use it for anything new.

---

## Authentication

All requests require a bearer token. Get one from the dashboard or use the service account flow.

```
Authorization: Bearer <token>
```

We also support API key auth for legacy integrations (FishGuard Pro, AquaTrack v3):

```
X-API-Key: fb_live_key_9mR3tK7wP2qX5vL8nA0cJ4bD6hF1yI
```

<!-- TODO: document the HMAC signing option — Priya said it's ready but I haven't had time to test it
     and I don't want to publish docs for something I don't understand yet -->

---

## Certificates

### POST /certificates/issue

Issues a biosecurity movement certificate for a batch of fish moving between zones.

**Request body:**

```json
{
  "farm_id": "string (required)",
  "origin_zone": "string (required)",
  "destination_zone": "string (required)",
  "species": "string — use FAO species code, e.g. SAL_SAL for Atlantic salmon",
  "batch_weight_kg": number,
  "batch_count": number,
  "transport_method": "live_well | container | dry",
  "inspector_id": "string (required)",
  "issue_timestamp": "ISO 8601",
  "notes": "string, optional, max 2000 chars"
}
```

**Response 201:**

```json
{
  "cert_id": "FBC-2026-XXXXX",
  "qr_payload": "base64 encoded QR blob",
  "valid_until": "ISO 8601 — defaults to 72h from issue, or zone rule if shorter",
  "zone_clearance_level": "FULL | CONDITIONAL | RESTRICTED",
  "pdf_url": "https://cdn.finbreak.io/certs/FBC-2026-XXXXX.pdf"
}
```

**Errors:**

| Code | Meaning |
|------|---------|
| 400 | Bad request — usually missing fields, check `errors[]` in response body |
| 403 | Farm not authorized for this zone pair |
| 409 | An open cert already exists for this batch (check `existing_cert_id` in response) |
| 422 | Zone pair is blocked due to active disease event — see `/zones/status` |
| 503 | Cert signing service is down (this happens more than I'd like, see CR-2291) |

> ⚠️ The `batch_count` and `batch_weight_kg` fields are both optional individually but at least one must be present. I know. It's weird. It was a compromise with the Norwegian Directorate of Fisheries integration. Don't ask.

---

### GET /certificates/{cert_id}

Fetch a certificate by ID. Works for both active and expired certs.

**Path params:**

- `cert_id` — FBC-prefixed certificate identifier

**Response 200:**

```json
{
  "cert_id": "FBC-2026-00441",
  "status": "ACTIVE | EXPIRED | REVOKED | SUPERSEDED",
  "farm_id": "string",
  "origin_zone": "string",
  "destination_zone": "string",
  "issued_at": "ISO 8601",
  "valid_until": "ISO 8601",
  "revoked_at": "ISO 8601 or null",
  "revocation_reason": "string or null",
  "chain": ["FBC-2026-00389", "FBC-2026-00441"]
}
```

The `chain` field lists the cert history for this batch in order. Very useful for audits. Took me a week to get this right, пожалуйста don't change the schema without talking to me first.

---

### DELETE /certificates/{cert_id}

Revokes a certificate. This is permanent. There is no undo. I'm serious.

**Request body:**

```json
{
  "reason": "string (required)",
  "revoked_by": "string — user or service account ID"
}
```

**Response 200:**

```json
{
  "cert_id": "string",
  "revoked_at": "ISO 8601"
}
```

Only farm owners and zone authority accounts can call this. We had an incident in April where a contract inspector accidentally bulk-revoked 14 certs. Not great. JIRA-8827 has the post-mortem.

---

### GET /certificates

List certificates with filters. Paginated.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `farm_id` | string | Filter by farm |
| `zone` | string | Origin OR destination matches |
| `status` | string | ACTIVE, EXPIRED, REVOKED, SUPERSEDED (comma-sep for multiple) |
| `species` | string | FAO species code |
| `issued_after` | ISO 8601 | |
| `issued_before` | ISO 8601 | |
| `page` | int | Default 1 |
| `page_size` | int | Default 50, max 500 |

**Response 200:**

```json
{
  "total": 1482,
  "page": 1,
  "page_size": 50,
  "results": [ /* array of certificate objects, same schema as GET /certificates/{id} */ ]
}
```

---

## Zones

### GET /zones

Returns all biosecurity zones. This list doesn't change often but please cache it client-side — we've had people hammering this at 10rps for no reason (looking at you, AquaTrack).

**Response 200:**

```json
{
  "zones": [
    {
      "zone_id": "string",
      "name": "string",
      "region": "string",
      "country_code": "ISO 3166-1 alpha-2",
      "authority": "string — regulatory body",
      "cert_validity_hours": 72,
      "adjacent_zones": ["zone_id", "..."]
    }
  ]
}
```

---

### GET /zones/{zone_id}/status

Current biosecurity status for a zone. Check this before issuing certs if you're doing anything automated.

**Response 200:**

```json
{
  "zone_id": "string",
  "status": "CLEAR | WATCH | ALERT | LOCKDOWN",
  "active_events": [
    {
      "event_id": "string",
      "disease_code": "string — OIE disease code",
      "severity": "LOW | MEDIUM | HIGH | CRITICAL",
      "declared_at": "ISO 8601",
      "affected_since": "ISO 8601",
      "movement_restrictions": {
        "inbound": "ALLOWED | CONDITIONAL | BLOCKED",
        "outbound": "ALLOWED | CONDITIONAL | BLOCKED"
      }
    }
  ],
  "last_updated": "ISO 8601"
}
```

Status goes stale if we haven't gotten a ping from the zone authority in >4h. You'll see `"data_confidence": "STALE"` in the response if that's the case. Plan accordingly.

---

### GET /zones/{zone_id}/rules

Returns the cert issuance rules for a specific zone — required tests, hold periods, inspector certifications needed, etc. This endpoint is a bit of a mess right now, schema is in flux.

<!-- TODO: once Mattias finalises the Norwegian zone rule format we can make this consistent
     blocked since March 14 — ask him about it, not me -->

**Response 200:** *(schema unstable, do not rely on field names, I'm warning you)*

```json
{
  "zone_id": "string",
  "rules_version": "string",
  "required_tests": [],
  "hold_period_hours": 0,
  "inspector_cert_required": "string or null",
  "raw_authority_text": "string — sometimes in Norwegian, sorry"
}
```

---

## Disease Events

### POST /events/report

Submit a disease event or suspected outbreak report. This feeds directly into the zone status system and can trigger movement blocks, so make sure your data is right before you call this.

**Request body:**

```json
{
  "zone_id": "string (required)",
  "farm_id": "string (required)",
  "disease_code": "string — OIE code (required)",
  "suspected": true,
  "detection_timestamp": "ISO 8601 (required)",
  "affected_pen_ids": ["string"],
  "mortality_rate_pct": number,
  "clinical_signs": "string, free text",
  "lab_reference": "string — your internal lab sample ID if you have one",
  "reported_by": "string"
}
```

**Response 202:**

```json
{
  "event_id": "EVT-2026-XXXXX",
  "status": "RECEIVED | UNDER_REVIEW | CONFIRMED | DISMISSED",
  "auto_restrictions_applied": true,
  "restrictions": {
    "zones_affected": ["string"],
    "inbound_blocked": true,
    "outbound_blocked": true
  },
  "notify_authority": true,
  "authority_notified_at": "ISO 8601 or null"
}
```

When `auto_restrictions_applied` is true, we've already locked down zone movement. This is intentional — better to be too cautious than let IHN spread to the next pen. Rodrigo and I argued about this for a week and I still think I'm right.

---

### GET /events/{event_id}

Fetch event details and current status. Auditors love this one.

---

### PATCH /events/{event_id}

Update an event — mostly used to add lab results or escalate/dismiss.

**Request body:**

```json
{
  "status": "CONFIRMED | DISMISSED | ESCALATED",
  "lab_confirmed": true,
  "lab_result_url": "string",
  "update_notes": "string"
}
```

Only zone authority accounts or the original reporting farm can do this. We do log every update. 가능하면 dismiss하기 전에 꼭 lab confirmation 기다려.

---

## Webhooks

You can register webhooks to get notified on cert issuance, revocation, and zone status changes. See `/webhooks` CRUD endpoints (not documented here yet, sorry, it's on the list — #441).

Webhook payloads are signed with HMAC-SHA256 using your webhook secret:

```
X-FinBreak-Signature: sha256=<hex digest>
```

Webhook secret for staging (rotate this before prod, I keep forgetting):

```
fb_whsec_staging_3Kx9mR2tP7qW5vL8nA0cJ4bD6hF1yI0sE
```

---

## Rate Limits

| Tier | Requests/min |
|------|-------------|
| Free | 30 |
| Standard | 300 |
| Enterprise | 2000 |
| Zone Authority | unlimited (please don't abuse this) |

429 responses include `Retry-After` header. Burst of 2x limit is allowed for up to 10 seconds — this was the source of a lot of confusion, see the changelog for v2.1.0.

---

## Changelog

**v2.3.1** — June 2026  
- Added `chain` field to certificate response  
- Fixed timezone handling bug in `valid_until` calculation (this was causing certs to expire 1h early in certain EU timezones, sorry about that)

**v2.3.0** — April 2026  
- Disease event endpoint now supports `suspected: true` flag  
- Auto-restriction logic moved server-side (was client-side before, nobody was actually implementing it correctly)

**v2.2.0** — February 2026  
- Zone status `STALE` confidence indicator  
- Paginated cert list endpoint

**v2.1.0** — December 2025  
- Burst rate limiting  
- Webhook signing

**v2.0.0** — October 2025  
- Full rewrite from v1, don't look at the v1 source code, just don't