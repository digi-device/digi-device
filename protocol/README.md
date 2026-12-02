# Protocol

Source of truth for communication between the host (laptop or phone) and the device (Pico 2 W). Status: draft, transport and firmware language still undecided.

## 1. Principles

1. The device runs on its own when disconnected and syncs interim data on connection.
2. The device enforces hard limits and safe stops locally.
3. The device stores compact binary. The host converts it to readable data.
4. The device deletes data only after the host acknowledges it.
5. All timestamps are UTC. Time zone conversions should be done on host.

## 2. Message envelope

Every message carries:

| Field | Meaning |
|---|---|
| `protocol` | Protocol version |
| `device_id` | Which device |
| `boot` | Boot counter, incremented at every reset |
| `seq` | Sequence number, counted per stream and per boot |
| `ts` | Timestamp (device clock; the host maps it to UTC at sync) |
| `type` | Message type (section 3) |
| `data` | Key-value pairs for that type |
| `crc` | Checksum (IEEE 802.3, used in zlib) |

## 3. Message types

Host to device:

| Type | Contents | Rate |
|---|---|---|
| `command` | Acid and base pump rates, start, stop, emergency stop, reset | On change |
| `config` | Target pH, tolerance, hard stops, max dose per hour, controller gains, profile ID, config revision and author role | On change |
| `time_sync` | Four-timestamp exchange (section 5) | At connect |
| `pull` | Request records by stream and sequence range | During sync |
| `commit` | Acknowledge everything up to a sequence number so the device may delete it | End of sync |
| `ack` / `error` | Message ID, success or reason for rejection | Per message |
| `heartbeat` | Link alive | Up to every few seconds |

Device to host:

| Type | Contents | Rate |
|---|---|---|
| `sample` | pH, acid and base amount delivered, stirrer state, flags | About 1 Hz live |
| `dose` | Each dose event with exact volume | Per dose |
| `fault` | Code, severity, timestamp, count | On event, and all on sync |
| `status` | Mode, config revision, uptime, reset reason, firmware version, free storage | At connect and periodically |
| `calibration` | Probe calibration points, offsets, when done | When calibrated |
| `manifest` | What the device holds per stream (first and last sequence, byte count) | Start of sync |
| `ack` / `error` | Message ID, success or reason for rejection | Per message |
| `heartbeat` | Link alive | Every few seconds |

`ack` / `error` and `heartbeat` are sent in both directions.

## 4. Sync

1. Host connection
2. Authentication
3. Send `time_sync`
4. Device returns `status` and `manifest`
5. Host pulls sync-able data
6. Commits occur
7. Interrupted sequences are retired

Streams are separate logs, each with its own sequence counter: samples, doses, faults, audits.

Chunks: aligned to a flash page, with a header (block sequence, record count, CRC). Within a chunk, a base timestamp plus small deltas keeps size down.

## 5. Time

Four-timestamp exchange (NTP style), repeated a few times, keeping the exchange with the smallest delay:

    offset = ((t1 - t0) + (t2 - t3)) / 2
    delay  = (t3 - t0) - (t2 - t1)

- t0 host sends, t1 device receives, t2 device replies, t3 host receives.
- Tens of milliseconds is enough for pH. The device clock only needs to be consistent with itself.
- The Pico's crystal drifts about 2 to 3 s per day. Keep the offset from each sync so the host can correct the drift linearly between syncs.
- Without a battery-backed clock, time is lost at power loss. Either fit an external RTC (e.g. DS3231) or log boot count and uptime and let the host reconstruct the time. Not decided.

## 6. Device storage

| Item | Value |
|---|---|
| Flash | 4 MB; about 2 MB reserved for logs |
| Record size | About 16 bytes binary (timestamp, pH, two amounts, flags) |
| Wear | Ring buffer, so each sector is erased about once a week |
| Flush | Flush the RAM buffer on every dose and fault to limit loss at power cut |

Tiered retention (older data is averaged, not dropped):

| Tier | Resolution | Keeps | Approx. size |
|---|---|---|---|
| 1 | Raw, about 10 s | 24 hours | 140 KB |
| 2 | 1 minute, mean / min / max | 7 days | 240 KB |
| 3 | 1 hour, mean / min / max | 90 days | 50 KB |

Rules: dose totals are exact sums, never averaged. Faults and dose events are never thinned. If storage is full, overwrite the oldest and mark the gap.

## 7. Faults, audits and config

- The device keeps a persistent fault log (code, severity, timestamp, count, reset reason). It sends all of it on sync and clears an entry only after `commit`.
- The host holds the full audit log. The device keeps only what the host can't know (applied config revisions, resets, local safety actions) and deletes them after `commit`.
- The device stores the last accepted config in flash. Mode is read at reset only, and after a watchdog or brownout reset the device restarts from that config.
- Every config has a revision number and the role of its author (user or professional).
- Absolute hardware limits can only be changed by reflashing over USB.

## 8. Security

1. BLE LE Secure Connections with bonding, so the link is encrypted. The Pico has no display, so use a fixed or printed passkey, or out-of-band pairing with a QR code.
2. Application layer: HMAC-SHA256 on every command and config, with a per-device key set over USB and a counter against replay.
3. The host enforces user and professional roles. The device checks only the signature and the absolute hardware limits.

## 9. Transport

- BLE: 1 MB takes about 35 to 100 s after MTU negotiation. iOS Safari has no Web Bluetooth, so use a native app or Chrome on a laptop or Android.
- Wi-Fi or serial: faster for bulk sync. Open decision.
- Live data during pre-testing is streamed continuously.

## 10. Open items

1. Transport (BLE only, or BLE plus Wi-Fi or serial).
2. Firmware language (MicroPython or C).
3. External RTC or reconstruct time on the host.
4. Which settings are professional-only.
5. Fault code list and severities.
6. Exact record layouts and units.

## 11. Schema and API

The backend reads the YAML once at startup and builds the classes in memory. No Python files are generated.

| Path | What |
|---|---|
| `schema/*.yaml` | Source of truth: constants, enums, envelope, messages, flash records |
| `schema/meta.schema.json` | JSON Schema that validates the YAML |
| `api/__init__.py` | Public entry point: `load_protocol()` |
| `api/wire/loader.py` | Reads and checks the schema, builds enums and dataclasses |
| `api/wire/codec.py`, `api/wire/frame.py` | Pack/unpack of fields, and envelope + CRC framing |

```python
from protocol.api import load_protocol

proto = load_protocol()                      # once, at backend startup; raises SchemaError if the YAML is bad
env = proto.Envelope(device_id=b"\x01" * 8, boot=1, seq=1, ts=0)
sample = proto.device_to_host.Sample(ph=5.0, acid_ul=0, base_ul=0, flags=1)
data = proto.encode(env, sample)
env, msg = proto.decode(data, "device_to_host")
proto.enums.Fault.PUMP_ACID_STALL            # enums are IntEnum; proto.severity maps faults to severity
```

Checks at load: JSON Schema, unique ids and names, enum and stream references, record offsets (no overlap or gaps), and the CRC check value. Tests: `tests/test_protocol_schema.py`, `tests/test_protocol_codec.py`. Needs `pip install -e ".[protocol]"` (pyyaml, jsonschema).
