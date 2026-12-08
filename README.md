<div align="center">

<img src="https://entia.systems/assets/entia_logo_official.png" alt="ENTIA" width="160"/>

# ENTIA Certificates Ledger

**Historical hash ledger of the ENTIA Notaría Digital pilot. Service suspended.**

</div>

---

## Status

ENTIA Notaría Digital is **suspended since 2026-08-18**: sale and issuance of certificates are disabled. This repository is kept as a historical record and receives no new certificates.

## What this repository contains

The `/certs/` directory holds the four records produced during the March 2026 pilot. All of them are **test or internal documents** (for example `test_ledger.pdf`, `contrato_prueba_e2e.pdf`, `test_notaria.txt`); none corresponds to a customer.

Each record contains:

```json
{
  "cert_id": "CERT-F035EBF0BD4C",
  "file_name": "contrato_prueba_e2e.pdf",
  "file_hash_sha256": "55f63455ce666d0460b5b60807e1d9c92110180a858c753486061cbb59302c3f",
  "timestamp_utc": "2026-03-17T12:03:07.909938+00:00",
  "tsa_provider": "FreeTSA.org",
  "aware_seal": "3a2c9a98...",
  "entity_id": "E-ES-TEST-00000001",
  "document_type": "contrato",
  "standard": "RFC 3161 . eIDAS . SHA-256 . Aware Seal"
}
```

## What these records are not

- **Not qualified electronic timestamps.** The timestamps were requested from FreeTSA.org, a free RFC 3161 service that is not a qualified trust service provider under eIDAS (EU) 910/2014.
- **Not qualified electronic signatures or seals.** No qualified certificate was used.
- The `standard` field inside each record mentions eIDAS; it describes the intended design of the pilot, not a qualified status the records have.
- The public verification endpoint is not available while the service is suspended.

What a record does show: that a file with that SHA-256 hash existed when the record was committed to this repository, as evidenced by the Git history.

## Company

**PrecisionAI Marketing OÜ** · Registrikood 17048063 · DUNS 565868914

Sepapaja tn 4, 11415 Tallinn, Estonia

[entia.systems](https://entia.systems)
